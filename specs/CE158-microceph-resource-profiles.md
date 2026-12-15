---
index: CE158
title: "MicroCeph: Resource Profiles and EPA Orchestrator Integration"
type: implementation
status: drafting
created: 2026-12-04
authors:
  - Peter Sabaini
reviewers: []
---

# MicroCeph: Resource Profiles and EPA Orchestrator Integration

## Abstract

MicroCeph is adding cluster-wide resource profiles per Ceph service, starting with OSDs (mirroring the `ceph-osd` charm's `performance-profile`). A profile aligns a daemon's CPUs, memory, and network addresses with the NUMA node of its underlying hardware.

On each host, `microcephd` discovers the hardware topology, plans all managed daemons together, claims CPUs from the EPA orchestrator, and rolls out changes one host at a time. Profiles, rollouts, and each daemon's applied settings are stored in `dqlite` and exposed over the REST API, while CPU claims live in EPA. Each host mirrors its applied settings to one local file per daemon so a start wrapper (`microceph-launch`) can apply them even when `microcephd` or `dqlite` is down, and `microcephd` verifies running daemons against their applied settings. 

## Rationale

* **Performance:** On multi-socket hosts, unpinned OSDs can split threads, memory, NVMe drives, and NICs across NUMA nodes, adding cross-socket latency to every I/O.
* **Co-location:** In Sunbeam, `openstack-hypervisor` records pinned VM CPUs in EPA; OSD CPUs should be tracked in the same place.
* **Parity:** Gives operators the same profile names and behavior as the `ceph-osd` charm.
* **Ceph's limits:** `osd_numa_auto_affinity` only pins when both NICs and the drive share a node, claims the entire node, and lacks memory policies or CPU accounting.
* **Snap limits:** All OSDs share one snap service (ruling out per-OSD drop-ins), strict confinement prevents managing the EPA snap, and `dqlite` replaces charm peer-relation coordination.

## Specification

### Configuration and API

Profiles apply cluster-wide per service with no host overrides—meaning a host that cannot meet `performance` blocks. Every service starts as `unmanaged`, and only `osd` is supported initially. Profiles (and optional per-tier CPU overrides) are stored in `resource_profiles` in `dqlite`, keyed by service.

```bash
microceph cluster resources set <service> <profile> [--cpus <count|nvme=N,hdd=M>]
microceph cluster resources status [<service>] [--dry-run <profile>] [--json]
microceph cluster resources retry
```

* **`--cpus` overrides:** Accepted only by `performance`. Takes either one integer for every device tier (`--cpus 20`) or per-tier pairs (`--cpus nvme=20,hdd=6`, where `nvme` covers all non-rotational devices). Each `set` replaces earlier overrides; omitting `--cpus` restores the profile's defaults.
* **REST API:** All CLI commands wrap the API, which is also available to charms and automation:
  * `GET/PUT /1.0/resource-profiles` — read desired profiles and recent rollouts; set a service profile (queues a rollout and returns its generation).
  * `POST /1.0/resource-profiles/retry` — resume a failed generation.
  * `GET /1.0/resource-profiles/host` (`?service=&dry-run=`) — live per-host topology, plan, applied settings, launch report, and drift.
  * `GET /1.0/resource-profiles/settings` (`?member=&service=`) — read applied daemon settings directly from `dqlite` (works even when members are unreachable).


### OSD Profiles

CPU columns show logical CPUs per OSD based on the data device tier:

| Profile | NVMe/SSD CPUs | HDD CPUs | NUMA alignment | Memory policy | Without EPA | If unmet |
| --- | --- | --- | --- | --- | --- | --- |
| **unmanaged** (default) | none | none | Keep existing untouched; new OSDs use Ceph defaults | unchanged / default | n/a | n/a |
| **performance** | 16 (`--cpus`) | 4 (`--cpus`) | Strict (drives, cluster NIC, memory) | bind | Whole-node pinning | Host blocked |
| **balanced** | 8 | 2 | Best effort | preferred | Whole-node pinning | Degraded (warning) |
| **minimal** | 2 | 2 | None | default | CPUs counted, unpinned | Degraded (warning) |

* **`unmanaged` semantics:** Matches `ceph-osd` ("don't touch"). Switching a service back to `unmanaged` leaves existing daemon settings, pinning, and EPA claims in place without restarting running OSDs (`status` shows `unmanaged (keeps <profile>)` and continues verifying them). Newly added OSDs start unmanaged with Ceph defaults.
* **Device tier:** Determined from `queue/rotational` and the device name (`nvme*` vs. other non-rotational vs. rotational). Unknown tiers (e.g., file-backed loop OSDs) use flash budgets and are marked degraded.
* **NUMA node:** Takes `block.db` and `block.wal` devices into account alongside the data device; an OSD gets a node only if all present devices share it.
* **EPA claim refusal vs. no EPA:** Whole-node pinning applies only on hosts intentionally running without EPA. When EPA is active and refuses a claim (e.g., `general` pool exhausted), `performance` blocks the host; `balanced` and `minimal` do not fall back to whole-node pinning (which would overlap existing EPA claims on that node)—instead, if the daemon already holds a valid prior placement/claim, MicroCeph retains it and reports `degraded`, and otherwise starts the daemon with CPUs unpinned and reports `degraded`.

### Discovery and Planning

* **CPUs:** Online CPUs in each node's `cpulist`, minus `cpu/isolated`. Non-NUMA hosts count as node 0.
* **Devices:** Partitions, `dm-crypt`, LVM, and NVMe multipath (falling back to subsystem controller paths on kernels without a `multipath/` directory) resolve to their physical devices to determine the NUMA node.
* **NICs:** Bonds, VLANs, and bridges resolve to their physical leaf devices (ignoring virtual ports). An interface gets a NUMA node if all its physical leaves share that node (so active-active bonds whose legs sit on one NUMA node are local to it), or for an active-backup bond with a `primary` leg, the primary leg's node. Any other bond or interface whose leaves span multiple NUMA nodes is tracked as *spanning*: under `performance`, a spanning cluster-network interface blocks the host unless a wholly local cluster interface exists on that node; under `balanced` (and for `public_network` when `cluster_network` is separate), it is usable behind wholly local interfaces with a warning. Administratively down interfaces and link-local, host-scoped, temporary, deprecated, tentative, or DAD-failed addresses are ignored.
* **Single-node hosts:** Devices and NICs without a reported node default to the host's single usable NUMA node and count as aligned.
* **Networks:** `public_network` is read from MicroCeph config and `cluster_network` from Ceph config (`ceph config get`). When `cluster_network` is unset, `public_network` stands in for it under strict rules (and can block `performance`). When `cluster_network` is set, `public_network` is best effort even under `performance` (a missing or spanning public address on a multi-node host degrades rather than blocks). If no up cluster-network interface reports a NUMA node (e.g., virtual NICs), `performance` degrades rather than blocking.
* **Planning:** All managed daemons on a host share one CPU budget, placed in order of alignment: strict, then best effort, then none. Blocking profiles are all-or-nothing per service. Each daemon ends up `unmanaged`, `ok`, `degraded` (with a reason), or `blocked`.
* **Pinning:** On hosts intentionally running without EPA, `performance` and `balanced` pin to all usable CPUs on the daemon's NUMA node while `minimal` stays unpinned. When EPA is present, daemons pin only to CPUs claimed from EPA; if EPA refuses a claim under `balanced` or `minimal`, the daemon retains a valid prior placement or runs with CPUs unpinned (marked `degraded`) rather than falling back to whole-node pinning.
* **Addresses and Ceph options:** Pinned OSDs bind `public_addr` and `cluster_addr` on their node when available, pass `ms_bind_before_connect=true` so outbound connections also originate from those addresses, and set `osd_numa_auto_affinity=false` with `osd_numa_node=-1` so Ceph does not widen CPU affinity.

### Settings and Start Wrapper

Each host records the settings applied to its daemons in `dqlite` (`resource_daemon_settings`: member, service, ID, profile, generation, node, CPUs, memory policy, addresses, Ceph options, and claim name; rows cascade-delete with their member). Only a host's own `microcephd` writes its rows.

Each host atomically mirrors its rows to `$SNAP_COMMON/data/resources/<service>.<id>.json` so daemons still start pinned when `microcephd` or `dqlite` is down. `microcephd` re-syncs local files from `dqlite` on startup and every 10 minutes, deleting files with no row. Writes update `dqlite` first, then the local file (removing any stale file if the file write fails); removals delete the local file first, then `dqlite`, so a daemon never starts on CPUs it may no longer hold. Daemons without settings start unmanaged.

Start scripts invoke daemons via `run_managed`, which runs `microceph-launch --service osd --id N -- ceph-osd ... --id N`. The wrapper:

1. Locks its OS thread and validates the file against live online (non-isolated) CPUs, NUMA nodes, and configured addresses.
2. Applies CPU affinity (`sched_setaffinity`) and memory policy (`set_mempolicy`: `bind` or `preferred`), which persist across `exec` and `fork`.
3. Inserts Ceph options after `argv[0]`, keeping `--id N` last (required by `killOSD`).
4. Writes `<service>.<id>.launch.json` (local runtime state: managed flag, generation, CPUs, drift; omitted when no settings file or drift exists) and `exec`s the daemon.

The wrapper never blocks a start. If hardware or an address is missing, the file is corrupt, topology cannot be read, or a syscall fails, any partial affinity or policy is reset and the daemon starts unmanaged with its original arguments and inherited CPU mask, reporting drift.

### OSD Restarts

A host turn restarts OSDs one at a time, only touching running OSDs (an active `osd` snap service with a live `ceph-osd` process) whose settings changed or drifted. Stopped or maintenance OSDs only get updated settings (and updated claims).

OSDs whose CPU claim stays the same or shrinks are processed before those needing more CPUs. Before stopping a running OSD to replace its EPA claim, MicroCeph checks EPA pool room: if room is insufficient, `performance` fails the turn while keeping the OSD on its current allocation, and `balanced`/`minimal` retain the OSD's valid prior allocation and report `degraded`.

1. Wait for `ceph osd ok-to-stop osd.N` to succeed (with a bounded timeout; failing the turn without stopping the OSD on timeout) so stopping `osd.N` cannot push PGs below `min_size` if another replica became unavailable between restarts.
2. Read `up_from` and whether `osd.N` already has a per-OSD `noout` flag from `ceph osd dump -f json`. Write `<service>.<id>.restart` (local crash-recovery marker recording `autostart_held` and `noout_added`) and hold autostart (skip the OSD if `ready.removing` already holds it).
3. If `osd.N` did not already have per-OSD `noout`, persist `noout_added: true` in `.restart` and run `ceph osd add-noout osd.N`.
4. Stop the OSD. If its EPA claim is being replaced, invalidate the old settings **before** releasing the old claim—deleting the local settings file first, then deleting the `resource_daemon_settings` row in `dqlite` (aborting before claim release if the `dqlite` delete fails)—so neither startup recovery nor `dqlite` resync can restart the OSD on CPUs it no longer holds. Then release the old claim and claim the new CPUs.
5. Write the new settings (`dqlite` first, then the local file), release autostart, update `.restart` (`autostart_held: false`), and reload the `osd` snap service (`snapctl restart --reload microceph.osd`) so only the stopped OSD respawns.
6. Wait until the OSD is up with a newer `up_from`. If `noout_added` is true, run `ceph osd rm-noout osd.N` (leaving pre-existing operator-set `noout` flags untouched). Remove `<service>.<id>.restart` only after autostart has been released and any rollout-owned `noout` has been cleared, then verify the OSD.

After the last restarted OSD, the turn waits for all PGs to become `active+clean` (scrubbing allowed; a timeout fails the turn) so the next host never starts on a degraded cluster. If any step fails after stopping, the OSD is started anyway (if old settings were invalidated or writing new settings failed, it restarts unmanaged rather than on CPUs it may no longer hold), any rollout-owned `noout` is cleared if possible, and the turn fails. On `microcephd` startup and periodic recovery, any remaining `<service>.<id>.restart` marker finishes releasing held autostart, reloads the `osd` service, and clears rollout-owned `noout` (only when `noout_added` is true) once the OSD is up—preserving any `noout` flag that was already set before the restart.

Turns hold their own lock separate from short settings/claim updates and re-plan until the daemon set stabilizes, so new OSDs still receive settings during long rollouts.

### EPA Integration

MicroCeph is strictly an EPA client. The operator or EPA charm sizes the `general` pool; EPA tracks claims without enforcing them.

* **Claims:** One non-preemptive claim per daemon (`microceph.<service>.<id>`) from the `general` pool. `performance` and `balanced` claim on the daemon's node; `minimal` claims on any node.
* **Reuse, replacement, and cleanup:** Valid claims are kept; a running daemon's claim is replaced only while the daemon is stopped, and any claim replacement invalidates both the local settings file and `dqlite` row before calling EPA release so a crash mid-swap cannot restart the daemon on released CPUs. Unused `microceph.*` claims are released on every apply (claims referenced by existing daemon settings, including under `unmanaged`, are kept). Removing an OSD or member releases its claims (failing on error unless `--bypass-safety-checks` or `--force` is passed).
* **Outages:** If EPA is unreachable while any managed daemon's settings hold a claim, apply fails rather than dropping claims and falling back to whole-node pinning.
* **Protocol:** Connects to `/var/snap/epa-orchestrator/current/data/epa.sock` (one JSON request per connection, v1.0). `list_allocations` must report `non-preemptive-allocations` and `cpu-pools`, and MicroCeph refuses to use EPA if any `microceph.*` claim exists in EPA's default (`isolated`) pool. Uses `allocate_numa_cores` (`numa_node`, `num_of_cores`) and `allocate_cores` (`num_of_cores: -1` releases a claim), sending and confirming `pool: general` and `preemption_policy: non-preemptive` on every response.
* **Access:** MicroCeph plugs a new EPA content interface for the socket (requires snap store auto-connect).

### Rollout Generations

Each profile change creates a generation in `dqlite` holding a snapshot of all profiles (including CPU overrides). Members take turns in sorted name order, and each host's daemon drives its own turn so rollouts survive CLI exits or daemon restarts.

* **States:** `queued`, `running`, `done`, `failed`, and `superseded`.
* **Queueing:** Changes made while a generation is `running` merge into one `queued` generation (last change wins).
* **Fail closed:** A failed turn marks the generation `failed` and pauses later hosts; timeouts never skip a host. Operators can `retry` (resetting failed turns to `pending` and resuming from the failed host without re-running completed hosts) or apply a new change, which marks the failed generation `superseded` so a failed rollout never traps the cluster.
* **Membership:** Pending members are excluded, departed members are skipped, and mid-rollout joiners have no turn row and immediately adopt the active generation's profiles for new OSDs.
* **Effective profile:** Hosts use the latest generation they completed; new OSDs on waiting hosts keep the previous profile.
* **Storage:** Stored in `resource_rollouts` and `resource_rollout_hosts` (pruning older `done`/`superseded` generations beyond the newest 20; `status` and the API return the latest 5). Members check for their turn every 15 seconds.

### Verification and Lifecycle

Daemons are verified after restart and every 10 minutes thereafter (alongside re-syncing local settings files from `dqlite`). Drift appears in `status`, escalates the host's reported state to `blocked`, and never triggers reallocation.

| Check | Source |
| --- | --- |
| **CPU affinity** | `Cpus_allowed_list` of every thread vs. applied settings (exact match) |
| **Memory policy** | First line of `/proc/<pid>/numa_maps` vs. applied settings |
| **Ceph options** | `config get` over the admin socket vs. applied settings (addresses matched by IP) |
| **Start** | Launch report (`launch.json`) |

* **New OSDs:** Receive settings before the `ready` stamp is written, so their first start is already pinned (errors log a warning and let the OSD start unmanaged rather than failing `disk add`).
* **Removals:** Removing an OSD stops it, then releases its claim and clears its settings. A failed claim release fails the removal (keeping settings intact so a retry still releases the claim) unless `--bypass-safety-checks` is passed, in which case settings are still cleared, a warning is logged, and the orphaned claim is released on the next apply once EPA recovers. Removing a member clears all settings and releases all claims (falling back to local files if `dqlite` is unreachable; failing removal on error unless `--force` is passed), and member deletion cascade-deletes its `resource_daemon_settings` rows.
* **Stopped OSDs:** Retain their settings.
* **Status:** Displays profiles, recent generations, host turns, and per-daemon plan, applied settings, last launch, pending changes, and drift (`--json` supported for automation). Unreachable hosts still display their applied settings from `dqlite`.

### Phasing

| Phase | Scope | Dependencies |
| --- | --- | --- |
| **1** | Discovery, planner, `status --dry-run` | None |
| **2** | `dqlite` applied settings, REST API, local file mirror, wrapper, addresses, whole-node pinning, memory policy, rollouts, verification | `process-control` on daemon app |
| **3** | EPA claims, CPU subsets, `minimal` pinning | New EPA content interface, store auto-connect |
| **4** | Performance profile pinning | None |
| **5** | Balanced profile pinning | None |



### Documentation Impact

* **How-to guide (`docs/snap/how-to/configure-resource-profiles.rst`, new)**
  * Previewing placement with `microceph cluster resources status osd --dry-run <profile>`.
  * Applying profiles and `--cpus` overrides, monitoring rollouts, recovering failed turns (`retry` vs. superseding with another profile), and the "don't touch" semantics of switching back to `unmanaged`.
  * Operational prerequisites: configuring per-socket `public_network` CIDRs at bootstrap, same-NUMA-node LACP bonding (`xmit_hash_policy=layer3+4`) vs. spanning bonds, host source-policy routing/ARP, NPS/SNC awareness, and using `balanced` (`preferred`) next to hugepage-backed VMs.
  * EPA setup: connecting the EPA content interface, sizing the `general` pool, and what happens during EPA outages.
* **CLI reference**
* **API reference:** in `docs/openapi/openapi.yaml`


## Further Information


### Risks

* **Ceph defaults:** Enabling a profile overrides choices Ceph currently makes silently (addresses and auto-affinity).
* **OOM risk:** Using `bind` next to hugepage-backed VMs can trigger OOM kills, so non-`performance` profiles use `preferred`.
* **Networking:** `public_network` is fixed after bootstrap; per-socket subnets must be configured up front, and operators manage routing and ARP.
* **Virtual hardware:** Loop files and virtio disks report no NUMA node (fine on single-node hosts, blocking `performance` on multi-node VMs); virtual NICs report no NUMA node (degrading `performance`).
* **Start path:** Because the wrapper runs on every OSD start, it must stay small and keep `--id N` last.
* **EPA outages:** Outages while claims are held cause apply to fail; orphaned claims are released once EPA recovers. Switching to `unmanaged` leaves existing claims in place until OSDs are moved to another profile or removed.


### charm-microceph

We will eventually also add support for driving EPA orchestration via the MicroCeph charm; however this is out of scope for this spec.


### References

* [CE160: MicroCeph: Static JSON CPU Resource Provider](CE160-microceph-static-cpu-resources.md) — companion specification for providing host-level CPU pools via a static JSON file instead of the EPA orchestrator (for non-EPA hosts and future `snapd`/cgroup-backed deployments).



