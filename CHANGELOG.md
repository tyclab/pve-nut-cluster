# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-11

### Added

- Optional `ACPI_TIMEOUT` in `pve-nut.conf`: the stop timeout of the `ACPI_VMIDS` guests in step 2 and tier 1 (the
  ACPI power button, `qm wait` for the rest of it, then the force stop). While `ACPI_VMIDS` lists a VM, step 2's bound
  is the longer of `ACPI_TIMEOUT` and `VM_TIMEOUT`, and the script bound and planned reserve grow by the difference.
  Unset or empty keeps `VM_TIMEOUT`, so an existing configuration changes nothing.

## [1.2.0] - 2026-12-11

### Added

- Optional `ACPI_VMIDS` in `pve-nut.conf`: the listed QEMU guests, such as Talos Linux nodes whose guest-agent
  shutdown starts a Kubernetes drain longer than Proxmox's stop timeout, are powered off through the QEMU monitor's
  `system_powerdown` (the ACPI power button) and `qm wait`; the other guests follow the standard path. Empty or
  omitted, the shutdown is unchanged.

## [1.1.2] - 2026-11-28

### Fixed

- Keep guests listed in `PARKED_VMIDS` stopped during UPS recovery, discarding their
  stale HA and plain-guest restore records. An empty or omitted list preserves ordinary recovery.

## [1.1.1] - 2026-10-08

### Fixed

- Correct the documented reserve sum to932s (332s above the unchanged600s threshold),
  matching the runtime calculator, with an exact budget-output regression test.

## [1.1.0] - 2026-10-08

### Fixed

- Retain pending restoration until guest runtime, HA runtime and configured application probes pass.
- Gate starts on exact snippet/storage readiness; retry with bounded attempts and one HA error recovery.
- Never restore or wake during FSD, unknown UPS state, or this boot's committed final wave.
- Retain failed wake state, serialize restore actors, and expose optional recovery metrics.
- Include command, edge-count, NFS/host teardown and UPS-output reserves in shutdown planning.

## [1.0.0] - 2026-09-29

### Added

- Final wave (`pve-nut-shutdown.sh`): HA park, watchdog release, parallel stop, force sweep, edge VMs last, NAS and
  peer wait before the killpower, halt. `--dry-run` and drill mode.
- Tier 1 shed at an upssched ONBATT timer, optionally halting a node; LB and FSD cancel it.
- Power-return restore: Wake-on-LAN of halted peers and HA re-adoption behind the node-online gate.
- Example NUT configs and an offline test suite.

[1.0.0]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.0.0

[1.1.0]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.1.0

[1.1.1]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.1.1

[1.1.2]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.1.2

[1.2.0]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.2.0

[1.3.0]: https://github.com/tyclab/pve-nut-cluster/releases/tag/v1.3.0
