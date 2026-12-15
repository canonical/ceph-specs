---
index: CE159
title: "MicroCeph: RGW Service Groups"
type: implementation
status: drafting
created: 2026-12-15
authors:
  - Utkarsh Bhatt
reviewers: []
---

# MicroCeph: RGW Service Groups

## Abstract

MicroCeph must support more than one RADOS Gateway (RGW) on a member. Pebble must control each gateway separately. A snap refresh must not stop a gateway that Pebble controls.

## Rationale

MicroCeph now runs one gateway per member. Separate gateways let an operator change an internal endpoint without an interruption to a public endpoint on the same member.

## Specification

### Configuration and API

A service group identifies a logical gateway across the cluster. Each member can have one gateway from each group. MicroCeph must record each group in `service_groups` and each instance in `grouped_services`.

The CLI and API must use the member and group names to select an instance. Existing commands without a group name must control only `default`. Each instance must have separate listener settings, TLS files, configuration, and a control socket. MicroCeph must not store TLS private keys in the cluster database.

### Gateway control and snap refresh

One Pebble supervisor must control the gateways on each member that runs RGW. An operator must be able to start, stop, or restart one gateway without an interruption to another gateway. MicroCeph must reject a listener conflict without a change to a running gateway.

The `microceph.rgw` snap service must use `refresh-mode: endure`. After a refresh, each running gateway must continue to use its previous revision until restart. An operator must be able to restart one gateway with the new revision.

### Migration

Upgrade one member at a time. The first refresh stops the old gateway. The new snap must start it under Pebble in `default` with the same Ceph identity, address, ports, and TLS certificate. A second migration attempt must not create a duplicate. Members without RGW must not start a gateway.

### Verification and Lifecycle

1. Upgrade a member with an active gateway. Write and read an S3 object through `default`.
2. Add a second gateway on that member. Send S3 requests directly to both gateways during another refresh. Check that the requests succeed and that neither process ID changes.
3. Restart only the second gateway. Check its executable revision. Check that `default` keeps its process ID and continues to serve S3 requests.

### Phasing

1. Move existing gateways to `default` under Pebble.
2. Permit additional groups after all members support them.

These steps do not require an intermediate snap release.

### Documentation Impact

Update the service installation guide, the TLS certificate guide, and the CLI and API references. Show how to select one gateway for a restart.

## Further Information

### Risks

The first refresh interrupts service on a member with one gateway. If another gateway is available, send traffic to it before the upgrade. After later refreshes, verify that a restarted gateway uses the executable and libraries from the new revision.

### charm-microceph

This specification does not include charm changes.

### References

* [MicroCeph service group schema](https://github.com/canonical/microceph/blob/main/microceph/database/schema.go)
* [RGW service placement](https://github.com/canonical/microceph/blob/main/microceph/ceph/services_placement_rgw.go)
