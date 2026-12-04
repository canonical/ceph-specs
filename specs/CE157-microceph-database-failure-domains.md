---
index: CE157
title: MicroCeph database failure domains
type: implementation
status: approved
created: 2026-11-06
authors:
  - John Ramsden
reviewers:
  - name: Peter Sabaini
    status: approved
    date: 2026-12-04
---

# MicroCeph database failure domains

## Abstract

MicroCeph records availability zones (AZs) for storage placement but does not use them to place database replicas. Using those zones for the database without restarting live members requires a change to how Microcluster bootstraps and joins a cluster.

## Rationale

MicroCeph uses Microcluster to run dqlite. A *failure domain* tells dqlite which members could fail together. Dqlite already prefers to place voting replicas in different domains. Without domain assignments, it cannot tell that two members are in different AZs. The proposed change would leave Ceph storage placement unchanged.

Microcluster v3.1.3 can [save a member’s failure domain](https://github.com/canonical/microcluster/blob/v3.1.3/doc/api.md#L117-L122), but dqlite must restart to use the new value. Even MicroCeph’s [`PreJoin` hook](https://github.com/canonical/microcluster/blob/v3.1.3/microcluster/types/hooks.go#L78-L80) runs after the member has joined, when it may already be voting. If one of three voters is offline, restarting a second breaks quorum and stops management writes.

## Specification

**Upstream prerequisite:** Ask Microcluster for a generic, optional hook that receives the current local database settings and returns the settings dqlite should use on its first start. If there is no hook, or the hook returns the settings unchanged, Microcluster uses the existing settings. On join, the hook should run after the token is accepted and provide an authenticated client for the member that accepted it.

MicroCeph would return the settings with the numeric `failure-domain` for the requested AZ. Microcluster, not the hook, would save those settings in `daemon.yaml` and start dqlite with them. This keeps AZ names and lookups in MicroCeph and leaves the join token unchanged. Enable AZ-based database placement only once MicroCeph ships this support. **Microcluster feature request:** [issue link pending].

### Replace host tags with zone assignments

MicroCeph [introduced `host_tags` for storage placement](https://github.com/canonical/microceph/commit/783a26a3e98e3bb33dba634dbd28ffd38658c9a5). Its only tag is `availability-zone`. Replace `host_tags` with two tables: `availability_zones` gives each zone name a stable numeric ID, and `member_availability_zones` records which zone each member belongs to. Ceph can use the name and dqlite can use the ID from the same assignment.

```sql
CREATE TABLE availability_zones (
  id   INTEGER PRIMARY KEY CHECK (id > 0),
  name TEXT NOT NULL COLLATE BINARY UNIQUE CHECK (name <> '')
);

CREATE TABLE member_availability_zones (
  member_id INTEGER PRIMARY KEY REFERENCES core_cluster_members(id) ON DELETE CASCADE,
  zone_id   INTEGER NOT NULL REFERENCES availability_zones(id) ON DELETE RESTRICT
);
```

On upgrade, copy the existing `availability-zone` tags into both tables in one schema migration transaction. Verify that every tagged member keeps its zone name before dropping `host_tags` in that transaction. This does not change the join policy or request a restart.

A member can have at most one assignment. Members in the same zone share one `zone_id`. A member without an AZ has no assignment row. Reserve ID `0` for dqlite’s default domain; do not create a zone for it.

When recording an AZ, look up or allocate its ID and save the member’s assignment in one transaction. Reuse a matching assignment; reject a conflicting one. Removing a member deletes only its assignment. Keep the zone even after its last member leaves so the name keeps its ID.

#### Example: three members in two zones

Before the change, `host_tags` stores one label per member:

| id | member_id | key | value |
| ---: | ---: | --- | --- |
| 41 | 101 | availability-zone | blue |
| 42 | 102 | availability-zone | blue |
| 43 | 103 | availability-zone | green |

After the change, `availability_zones` stores each name once. The IDs below are examples:

| id | name |
| ---: | --- |
| 1 | blue |
| 2 | green |

`member_availability_zones` connects each member to its zone:

| member_id | zone_id |
| ---: | ---: |
| 101 | 1 |
| 102 | 1 |
| 103 | 2 |

### Select the database join policy

Add the `domain_metadata` table with columns `key` (text primary key) and `value` (integer). Add the `database-failure-domain-policy-version` setting to this table. An absent row or value `0` keeps existing join behaviour. Value `1` requires new members to start in their AZ’s domain; it does not restart existing members. Reject an unreadable or unsupported version rather than treating it as `0`.

### Bootstrap and join in the requested AZ

Keep `--availability-zone` as the placement input. Supplying an AZ at bootstrap selects policy `1`; without an AZ, keep policy `0` and the existing storage placement rules. Under policy `1`, every joining member must supply a valid AZ. If the member cannot start in its assigned domain, fail the bootstrap or join rather than start in domain `0` and restart to correct it.

At bootstrap there is no database to query. MicroCeph would use ID `1` for the first named AZ and record that name with the same ID once the database opens. On join, only the joining member lacks a database: its hook would ask MicroCeph on the admitting member to look up the requested AZ, or allocate an ID if this is the first join from that zone.

Use the same bootstrap rule for `microceph cluster adopt`, which creates a new management database. Deferring Ceph setup with `--defer-ceph` does not change these rules.

### Stage existing members without restarts

Add the command `microceph cluster enable-database-failure-domains` and the MicroCeph endpoint `POST /1.0/cluster/database-domains/stage`. Have the command call this endpoint on any healthy member. Do not run it on upgrade. Finish any join, removal or upgrade first and keep membership fixed until the command returns.

Add the capability `database-failure-domain-v1` to the `supported` list served by `GET /1.0/cluster/capabilities`. Advertise it only when the daemon can both stage existing members without restarting them and use the required Microcluster support for AZ-based bootstrap and join. The capability means the software supports the feature, not that a running member has activated its assigned domain.

1. **Check every member before writing to any member.** Query `GET /1.0/cluster/capabilities?target=NAME` for `database-failure-domain-v1`, look up the member’s assigned `zone_id` in `member_availability_zones`, and read `failure-domain` from its `daemon.yaml`. A missing field in a valid file means `0`. A matching ID needs no write; `0` needs staging; any other ID is a conflict. If a check fails, finish checking the other members and report every affected member and reason. Make no changes if any member is unreachable, lacks the capability or assignment, has an unreadable or invalid file, or has a conflict.
2. **Stage only missing IDs.** After preflight succeeds, re-read each member’s saved ID before deciding whether to write. Skip a match. Stop on a read error or conflict without overwriting the file (for example, `node-103: expected 2 for green, found 7; left unchanged`). For `0`, set only `failure-domain` to the assigned ID with [`PATCH /core/1.0/daemon/config?restart=false`](https://github.com/canonical/microcluster/blob/v3.1.3/doc/api.md#L109-L122), then read the file again to verify the change.
3. **Enable the join policy.** Once every saved ID matches its assignment, check that membership is unchanged and set `database-failure-domain-policy-version` to `1` in the same transaction, unless it is already `1`. New joins use their assigned ID immediately.

Run the same checks even when the policy is already `1`. If every saved ID matches, succeed without writing. Report a member whose saved ID matches but whose active ID is still `0` as `pending restart`, not as a staging failure.

If staging fails after preflight, report what failed, leave the policy unchanged, and keep any IDs already saved. A retry uses the same assignments and skips those IDs. Staging never restarts a database, service or host.

### Activate during maintenance

Microcluster already loads `failure-domain` from `daemon.yaml` when MicroCeph starts. An unplanned restart can therefore activate a saved ID even if staging did not finish.

Leave restart timing to the operator.

An automatic rolling migration would have to recheck which members can vote at each step. If a restart request timed out, it could not safely assume that the voter was back. Saving `failure-domain` without issuing restarts avoids that uncertainty, and avoids cluster-wide serialization complexity.

### Report saved and active domains

Add the read-only `microceph cluster status` command backed by `GET /1.0/cluster/database-domains`. Example payload:

```json
{
  "policy": 1,
  "members": [
    {"name": "node-101", "zone": "blue", "expected": 1, "saved": 1, "active": 1},
    {"name": "node-102", "zone": "blue", "expected": 1, "saved": 1, "active": 0},
    {"name": "node-103", "zone": "green", "expected": 2, "saved": 2, "active": null},
    {"name": "node-104", "zone": null, "expected": null, "saved": 0, "active": 0}
  ]
}
```

To get a member’s active failure domain, connect to its running dqlite instance and call go-dqlite’s [`Client.Describe()`](https://github.com/canonical/go-dqlite/blob/v3.0.4/client/client.go#L267-L297). Report `NodeMetadata.FailureDomain` as `active`. If the member cannot be queried, report `null` rather than the saved value. No new Microcluster endpoint is needed.

Mark a member **configured** when `saved` matches its assigned ID. Show `pending restart` if it is configured but `active` is still `0`, and `unassigned` if it has no assigned zone. Name members with conflicting IDs and show `unknown` for unreadable values (`null` in the API). Report the cluster as **active** only under policy `1`, when all three IDs are known and match on every member.

## Further Information

Microcluster’s [failure-domain discussion](https://github.com/canonical/microcluster/pull/629#discussion_r2879460525) records why configuration before initialization was deferred. The [dqlite placement rules](https://github.com/canonical/go-dqlite/blob/v3.0.4/app/roles.go#L146-L204) describe how the database uses domains when assigning voters.
