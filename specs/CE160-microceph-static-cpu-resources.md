---
index: CE160
title: "MicroCeph: Static JSON CPU Resource Provider"
type: implementation
status: drafting
created: 2026-12-15
authors:
  - Peter Sabaini
reviewers: []
---

# MicroCeph: Static JSON CPU Resource Provider

## Abstract

This companion specification to [CE158](CE158-microceph-resource-profiles.md) adds a static JSON file as an alternative host-level CPU resource provider to the EPA orchestrator. On hosts that do not run EPA, operators or host automation place a structured `resources.json` file in MicroCeph's resource-provider directory (`$SNAP_COMMON/resource-provider/`).

MicroCeph detects at runtime whether that directory exposes an EPA Unix socket (`epa.sock`) or a static file (`resources.json`) behind one uniform CPU-allocation interface. Per-OSD CPU assignment stays inside `microcephd` and `dqlite`, and edits to `resources.json` never trigger live restarts: changes take effect only on explicit rollouts or newly added OSDs.

## Rationale

* **Non-EPA deployments:** Some environments do not deploy `epa-orchestrator` and prefer static host-level CPU partitioning (for example, paired with external systemd/cgroup v2 CPU isolation) without running an additional host daemon.
* **Avoid EPA lock-in:** CE158's topology discovery, planner, `dqlite` applied settings, rolling restarts, and `microceph-launch` wrapper are already decoupled from EPA; only the host-level CPU pool source varies. Abstracting EPA and static files behind one interface also leaves a clean path if `snapd` later provides host CPU budgets or cgroup v2 enforcement.
* **Host-level scope with structured pools:** Keeping the file strictly host-level lets MicroCeph own dynamic OSD-to-NUMA-node assignment across `disk add` and drive replacements, while a versioned, pool-structured JSON schema (rather than a flat CPU list) accommodates future `balanced` shared pools and non-CPU resource limits.

## Specification

### Uniform Provider Interface and Snap Content Wiring

Both the EPA client (CE158) and the static JSON provider implement the same internal CPU-allocation interface (`CPUClaimer`: availability check, eligible pool CPUs, active claims, per-node claim, host-wide claim, release).

* **Single `content` plug and target directory:** MicroCeph defines one `content` plug with a neutral `content: host-resources` tag targeting `$SNAP_COMMON/resource-provider`:

  ```yaml
  plugs:
    host-resources:
      interface: content
      content: host-resources
      target: $SNAP_COMMON/resource-provider
  ```

  MicroCeph ensures `$SNAP_COMMON/resource-provider` exists at install/startup (`mkdir -p`) when the plug is disconnected. Both `epa-orchestrator` and any future non-EPA provider snap expose matching `content: host-resources` slots.
* **Uniform snapd flow:** Because `snapd` `content` interfaces declare `read:` vs. `write:` only on the **slot** side, this single plug supports all three deployment models:
  1. **EPA snap connected (`write:` slot):** `snapd` bind-mounts `epa-orchestrator`'s directory onto `$SNAP_COMMON/resource-provider`, exposing `epa.sock`.
  2. **No snap connected (host static file):** Host automation (Ansible, MAAS, Juju, cloud-init) writes `/var/snap/microceph/common/resource-provider/resources.json` directly under `$SNAP_COMMON`. No extra plugs or `system-files` store approvals are needed.
  3. **Future provider snap (or `snapd` slot):** Connecting a matching `read:` or `write:` content slot mounts its `resources.json` (or future broker socket) at the exact same directory with no snap-interface changes in MicroCeph.
* **Runtime source and protocol detection:** `microcephd` detects the backend inside `$SNAP_COMMON/resource-provider/` by well-known filename, file type, and protocol handshake (never matching arbitrary `*.json` files, since EPA's data directory may contain internal state files):
  * `epa.sock` (`fs.ModeSocket`, verified via EPA `list_allocations` v1.0) → **EPA orchestrator** provider.
  * `resources.json` (`IsRegular()`, validated against static schema `version: 1`) → **Static JSON** provider.
  * Neither present → **No provider** (CE158 whole-node pinning for `performance`/`balanced`; unpinned for `minimal`).
  * Both `epa.sock` and `resources.json` present → **fail closed** with a conflict error rather than silently preferring one.
  *(If a single explicit path is supplied directly in tests or overrides, `os.Stat` selects EPA for a socket and static for a regular file.)*
* **Bind-mount shadowing and visibility:** While a `content` plug is connected (including via store auto-connect), `snapd`'s bind-mount inside MicroCeph's mount namespace shadows any file written to `/var/snap/microceph/common/resource-provider/` on the host. Switching from EPA to a host `resources.json` therefore requires disconnecting the plug first. `microceph cluster resources status` always reports the active provider (`epa`, `static`, or `none`) so the active source is explicit.

### Static File Format (`resources.json`)

The file is strictly **host-level** (no per-OSD entries) and uses a versioned JSON schema with named pools, reusing `"general"` as the default pool name to mirror EPA:

```json
{
  "version": 1,
  "pools": {
    "general": {
      "cpus": "4-31,68-95",
      "allocation": "exclusive"
    }
  }
}
```

* **`version`** *(integer, required)*: Format version; must be `1`. Unknown versions fail closed.
* **`pools`** *(object, required)*: Host-level resource pools keyed by name. Although v1 only consumes `"general"` (matching EPA's pool terminology), keeping `pools` as a named object ensures unique pool names and avoids a breaking schema change when additional Ceph services (e.g. `rgw`, `mon`) or separate exclusive/shared pools are introduced.
  * **`cpus`** *(string, required)*: Linux kernel CPU-list syntax (`"4-31,68-95"`). An empty string represents zero eligible CPUs.
  * **`allocation`** *(string, optional, default `"exclusive"`)*:
    * `"exclusive"`: MicroCeph assigns disjoint CPU subsets per daemon (no two OSDs overlap). Only supported value in v1.
    * `"shared"` *(future extension; rejected in v1)*: reserved for future `balanced` / overcommit support where daemons on the same NUMA node share that node's slice of the pool without spilling outside the pool. Any value other than `"exclusive"` fails closed in v1.
* **Validation (fail closed):** Malformed JSON, unknown `version`, invalid CPU-list syntax, a missing `"general"` pool, unrecognized pool names or unsupported `allocation` modes in v1 (relaxing these later is backwards-compatible), offline/non-existent CPUs, or CPUs overlapping kernel `cpu/isolated` fail validation rather than falling back to whole-node pinning.
* **Cgroup v2 `cpuset` check:** When a cgroup v2 `cpuset.cpus.effective` constraint is present and readable for the OSD service or snap (for example via systemd `AllowedCPUs=` or future `snapd` CPU budgets), every CPU listed in `resources.json` must also lie within that effective `cpuset`—failing validation otherwise rather than planning CPUs that `sched_setaffinity` would reject at launch. If no cgroup v2 `cpuset` constraint is active or readable, validation falls back to sysfs online non-isolated CPUs.

### CPU Allocation and State Tracking

* **Read-only file:** MicroCeph treats `resources.json` as strictly read-only and never writes back to it.
* **Allocation ledger in `dqlite`:** Per-daemon CPU assignments are already persisted in `resource_daemon_settings` (CE158) with no schema changes required. `Claims()` derives this member's active static allocations directly from its `resource_daemon_settings` rows.
* **Retaining valid allocations:** If a daemon's recorded CPUs in `resource_daemon_settings` still match its target CPU count, sit on its planned NUMA node, lie entirely within the current pool's `cpus`, and (for `"exclusive"` pools) do not overlap another daemon's allocation, the daemon keeps those CPUs without restarting.
* **Assigning new or changed allocations:**
  1. Intersect the pool's `cpus` with the target NUMA node's online non-isolated CPUs (or all usable host CPUs for `minimal`).
  2. For `"exclusive"` pools, subtract CPUs already held by other daemons on this host (from `resource_daemon_settings` plus in-flight allocations during the current turn).
  3. Select `count` free CPUs deterministically in ascending order, grouping complete physical cores / SMT sibling pairs (via `/sys/devices/system/cpu/cpuN/topology/thread_siblings_list`) so OSDs are not split across half-cores.
  4. If fewer than `count` free CPUs are available, fail the claim—producing the exact same CE158 outcomes (`performance` blocks the host while pre-flight room checks keep a running OSD on its prior valid allocation; `balanced`/`minimal` retain a valid prior placement if it still fits the pool, or run with CPUs unpinned and report `degraded`).
* **Crash safety:** Reuses CE158's restart sequence—before replacing a running OSD's allocation, old settings (local mirror file first, then `dqlite` row) are invalidated so a crash mid-restart can never respawn an OSD on CPUs reassigned to another daemon.

### Lifecycle: No Live Updates and No `inotify`

MicroCeph deliberately does **not** run an `inotify` watcher or automatically restart OSDs when `resources.json` changes. Auto-restarting on file modification would cause uncoordinated simultaneous OSD restarts across hosts whenever configuration management updates `resources.json` across a cluster.

`resources.json` is read only on demand:

* **`microceph cluster resources status` (and `--dry-run`):** Reads and validates the file live, showing the active provider (`static`), planned placement, and flagging any running daemon whose applied CPUs fall outside the current file's pool (or overlap under `"exclusive"`) as `pending` / out-of-pool—without restarting anything.
* **`disk add` (`PrepareNewOSDResources`):** Reads the file and allocates free CPUs for the new OSD before writing its `ready` stamp.
* **Applying edits cluster-wide (`set` / `retry`):** Re-running `microceph cluster resources set <service> <profile>` (even with the same profile) queues a new rollout generation, so hosts reconcile against the updated `resources.json` **one host at a time** with `ok-to-stop`, `noout`, and PG health waits. OSDs whose current CPUs remain valid within the updated pool are not restarted.
* **Missing or corrupt file (fail closed):** If daemons on a host hold static-pool allocations and `resources.json` becomes missing, unreadable, or invalid, apply fails rather than dropping allocations and falling back to whole-node pinning (matching CE158's EPA outage behavior).

### Documentation Impact

Update `docs/snap/how-to/configure-resource-profiles.rst` (introduced by CE158) to document:

* **Static JSON setup:** Placing `resources.json` at `/var/snap/microceph/common/resource-provider/resources.json`, the v1 JSON schema, and confirming `static` in `microceph cluster resources status`.
* **No live updates:** Explicitly state that editing `resources.json` never restarts running OSDs automatically (no `inotify`); operators must trigger a rollout (`microceph cluster resources set ...`) to reconcile existing OSDs one host at a time, while new OSDs (`disk add`) use the current file immediately.
* **Safe pool shrinking:** Unlike EPA (OS127), a static file has no lock preventing another host workload from reusing CPUs still held by running OSDs. When shrinking a pool, operators must update `resources.json`, wait for the MicroCeph rollout to finish, and only then assign freed CPUs to other workloads. (Growing a pool is safe immediately.)
* **Switching between EPA and static:** Disconnect the EPA content plug before placing a host `resources.json` (otherwise EPA's bind-mount shadows the host file), and release existing EPA claims before disconnecting EPA.

## Further Information

### Alternatives Considered

| Alternative | Why not |
| --- | --- |
| Separate `content` plugs per provider (e.g. `epa-orchestrator` + `host-resources`) | Proliferates snap plugs and store declarations as new providers are added; a single `host-resources` tag with filename/protocol detection keeps the snap interface uniform. |
| Flat CPU-list file (`4-31,68-95`) | Cannot express exclusive vs. shared pools for future `balanced` profiles, per-profile pools, or non-CPU budgets (e.g. memory). |
| Per-OSD static placement file (`osd.N -> cpus`) | OSD IDs are dynamic and change on disk replacement; splits ownership with `dqlite` and bypasses safe rollout orchestration. |
| `inotify` watcher on `resources.json` | Parallel config-management updates across hosts would trigger uncoordinated multi-host OSD restarts, violating one-host-at-a-time rollout safety. |
| `system-files` plug for `/etc/microceph/resources.json` | Still hardcodes a path at build time while adding Snap Store review and auto-connect overhead compared to `$SNAP_COMMON`. |

### References

* [CE158: MicroCeph: Resource Profiles and EPA Orchestrator Integration](CE158-microceph-resource-profiles.md)
* `OS127 - EPA: CPU pool config and charm relation`
