---
index: CE157
title: MicroCeph database failure domains
type: implementation
status: drafting
created: 2026-11-06
authors:
  - John Ramsden
reviewers:
  - name: Peter Sabaini
    status: approved
    date: 2026-12-04
  - name: Utkarsh Bhatt
    status: pending-review

---

# MicroCeph database failure domains

## Abstract

MicroCeph will use each member’s availability zone (AZ) as its database failure domain. Once Microcluster supports live updates, each member can apply its own domain without restarting dqlite or waiting for other members to apply theirs.

## Rationale

MicroCeph uses Microcluster to run dqlite. A *failure domain* tells dqlite which members could fail together. Dqlite already prefers to place voting replicas in different domains. Without domain assignments, it cannot tell that two members are in different AZs. The proposed change would leave Ceph storage placement unchanged.

Microcluster can [save a member’s failure domain](https://github.com/canonical/microcluster/blob/v3.1.3/doc/api.md#L117-L122), but dqlite must restart to use the new value. If one of three voters is offline, restarting a second breaks quorum and stops management writes. A live update keeps both remaining voters online, so they can apply their domains in either order or at the same time.

## Specification

### Update the running member through Microcluster

The proposed [dqlite `FailureDomain` request](https://github.com/canonical/dqlite/pull/935) changes the domain advertised by the node receiving the request, whether leader or follower. The change is in memory only. It does not change membership or voter roles. Placement can use the new domain on its next metadata poll.

Expose the request through go-dqlite and then through Microcluster’s daemon configuration API. MicroCeph supplies the numeric ID to its local Microcluster instance. Microcluster saves `failure-domain` in `daemon.yaml` for subsequent starts, applies it to the running local node and verifies the result with `Describe` on that same node. A successful save alone does not mean the domain is active.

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

On upgrade, copy the existing `availability-zone` tags into both tables in one schema migration transaction. Verify that every tagged member keeps its zone name before dropping `host_tags` in that transaction.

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

### Apply each member’s assignment independently

Keep `--availability-zone` and MicroCeph’s existing AZ admission rules. A cluster bootstrapped with an AZ requires one on join; a cluster without AZs continues to use domain `0`.

At bootstrap, adoption or join, dqlite starts in the default domain `0`. Once MicroCeph commits the new member’s AZ assignment, it asks Microcluster to save and apply the assigned `zone_id`. Deferring Ceph setup with `--defer-ceph` does not defer the database update.

When upgrading an existing cluster, each member looks up its `member_id` in `member_availability_zones` after the schema migration completes. If it finds a row, it asks Microcluster to save the row’s `zone_id` and apply it to the running dqlite instance.

On subsequent starts, dqlite uses the `failure-domain` saved in `daemon.yaml`. MicroCeph checks the member’s AZ assignment and asks Microcluster to correct any discrepancy.

Members apply their assignments independently. In the example above, members 101 and 102 are both in `blue`. If 101 advertises domain `1` while 102 still advertises `0`, dqlite temporarily treats them as being in different failure domains when placing voters.

If Microcluster fails to apply the assigned failure domain, MicroCeph logs the member name, the assigned `zone_id` and the error, then retries with backoff. Applying the same failure domain repeatedly is safe.

## Further Information

The [dqlite migration issue](https://github.com/canonical/dqlite/issues/930) describes the quorum risk of coordinated restarts. The [go-dqlite placement rules](https://github.com/canonical/go-dqlite/blob/v3.0.4/app/roles.go#L146-L204) describe how the database uses domains when assigning voters.
