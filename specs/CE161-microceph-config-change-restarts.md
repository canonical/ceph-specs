---
index: CE161
title: MicroCeph config change restarts
type: implementation
status: braindump
created: 2026-12-17
authors:
  - Abraham Pérez
reviewers:
  - name: Waiting for name
    status: pending-review
    date: 2026-12-17
---

# MicroCeph config change restarts

## Abstract

Some MicroCeph cluster config keys only take effect after an OSD restart, and the restart MicroCeph is designed to trigger for them stops every OSD on a host at once, does not check that the cluster can tolerate it, and does not tell the operator whether the change was applied. This spec proposes a restart that is safe for a cluster holding data and whose result the operator can see.

## Rationale

Unless `--skip-restart` is given, `microceph cluster config set` restarts the daemons listed for the key in the [config table](https://github.com/canonical/microceph/blob/main/microceph/ceph/config.go). For `cluster_network` that is `osd`.

Today this restart does not run for OSDs. The restart is skipped for services without a row in the `services` table, and OSDs never have one ([microceph#833](https://github.com/canonical/microceph/issues/833)). The command returns success and the OSDs stay on the old network. [microceph#966](https://github.com/canonical/microceph/pull/966) proposes a fix for the skip.

Once the skip is fixed, the existing restart path will run on OSDs again. That path has these gaps:

- **It restarts all OSDs of a host together.** A host runs all its OSDs under one snap service, and `snapctl restart microceph.osd` restarts them all.
- **It does not check the cluster first.** It does not ask Ceph whether the OSDs are `ok-to-stop` and does not set `noout`. It moves to the next member once the OSDs that were up are up again, without waiting for placement groups to recover.
- **Failures are invisible by default.** Without `--wait` the restart runs in the background and errors only reach the daemon log. The command has already returned success.
- **The config is saved before the restart and never rolled back.** If a restart fails, the saved value and the running daemons disagree, and nothing reports it.
- **There is no way to ask whether a change is applied.** `cluster config list` shows the saved value, not what each daemon is using.

MicroCeph already has the building blocks. [Maintenance mode](https://github.com/canonical/microceph/blob/main/microceph/ceph/maintenance.go) runs an `ok-to-stop` preflight check on a node's OSDs and can set `noout` before it optionally stops them. Config restarts do not use these operations.

## Specification

Apply the changes below to every config key whose daemon list includes `osd`. Other daemons keep the current behaviour unless stated.

### Restart one host at a time, with checks

Replace the current restart of `osd` with this sequence, run once per cluster member that has OSDs:

1. **Check.** Ask Ceph whether the host's OSDs are `ok-to-stop`, using the same operation as maintenance mode. If not, stop and report the host and the reason. Do not restart anything on that host or on later hosts.
2. **Protect.** Set `noout` if it is not already set. Remember whether this run set it.
3. **Restart.** Restart the OSD service on the host and wait for its OSDs to be up, as today.
4. **Wait for health.** Wait until no placement group is degraded or peering because of this restart before moving to the next host. Apply a timeout; on timeout, stop and report.
5. **Clean up.** After the last host, or on any failure, unset `noout` only if this run set it.

On a single-host cluster `ok-to-stop` fails for the host's OSDs, because stopping them takes every placement group offline. Add `--force` to skip step 1, and say in the error message that it exists.

### Make the default visible

Keep `--wait` and `--skip-restart`. Change what the command reports:

- With `--wait`, print one line per host with its result (`restarted`, `skipped: no OSDs`, `failed: <reason>`), and exit non-zero if any host failed.
- Without `--wait`, print that the restart continues in the background and how to check it (see below). Do not change the exit code.

Record the outcome of each run, per host, in the cluster database, so that a background run that fails leaves more than a log line.

### Report saved and running values

Add `microceph cluster config status [<key>]`, backed by `GET /1.0/configs/status`. For each key that needs a restart and each member, show the saved value, whether the member's daemons were restarted after the last change, and the result of the last restart run.

Example:

```
KEY              VALUE          MEMBER    STATE
cluster_network  10.0.1.0/24    node-101  applied
cluster_network  10.0.1.0/24    node-102  pending restart
cluster_network  10.0.1.0/24    node-103  failed: osds not ok-to-stop
```

### Retry

Running `config set` again with the same value, or a new `microceph cluster config apply <key>`, repeats the sequence only for members that are not `applied`. A retry never restarts a member that already applied the value.

### Open issues

- **How to detect `applied`.** Comparing daemon start time with the time of the change is simple but indirect. Asking each daemon for its running value (`ceph daemon osd.N config get`) is direct; whether it works for every key has not been checked.
- **Restart per OSD instead of per host.** The snap has one `microceph.osd` service for all OSDs on a host. Restarting OSDs one by one needs a different mechanism and may not be worth it.
- **Values a member cannot use.** What an OSD does when its host has no address in the new `cluster_network` has not been tested. Decide whether to validate the value on every member before saving it.
- **Scope.** Decide whether `rgw` keys, which restart `rgw`, should get the same per-host reporting.
- **Interaction with maintenance mode.** Decide what happens if a member is already in maintenance when a config change runs.

## Further Information

The reproduction and the validation of the fix for the skipped restart are in [this comment on microceph#966](https://github.com/canonical/microceph/pull/966#issuecomment-7823888872).

The restart skip for services without a placement record was added in [microceph@199502bd1](https://github.com/canonical/microceph/commit/199502bd1). The restart itself is in the [config endpoint](https://github.com/canonical/microceph/blob/main/microceph/api/configs.go).

An alternative is to stop restarting OSDs automatically and only document the manual step. That keeps the current code but leaves every operator to sequence the restarts by hand, which is the situation microceph#833 reported.
