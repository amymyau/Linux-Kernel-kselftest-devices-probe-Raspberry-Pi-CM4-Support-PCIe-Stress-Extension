# Linux Kernel `kselftest` (`devices/probe`) — Raspberry Pi CM4 Support & PCIe Stress Extension

Hardware validation and upstream Linux kernel `kselftest` enhancements targeting `tools/testing/selftests/devices/probe` on ARM64 (Broadcom BCM2711 / Raspberry Pi Compute Module 4).

## Overview

This repository documents two standalone improvements developed and validated on physical Raspberry Pi CM4 hardware:

1. **Raspberry Pi CM4 Board Topology Definition**
   - Added a platform board YAML file (`boards/raspberrypi,4-compute-module.yaml`) defining discoverable PCIe and USB controller/device topologies so `test_discoverable_devices.py` can validate sysfs device enumeration and driver binding on BCM2711 platforms.
2. **PCIe Link Retention & Sysfs Reset Recovery Stress Test (`--stress-pci`)**
   - Extended `test_discoverable_devices.py` with an optional `--stress-pci` mode to exercise PCIe endpoints beyond static presence checks.

## Design Rationale

### Why `--stress-pci` Is Opt-In

* **Safe Default CI Runs (Cold Boot):** Default `make kselftest` and `test_discoverable_devices.py` runs verify static device enumeration and driver binding after a cold boot. Keeping reset behavior opt-in avoids disrupting automated CI boards that rely on non-destructive boot checks.
* **Targeted Warm-Reset Validation:** Passing `--stress-pci` lets hardware validation engineers trigger an in-band sysfs endpoint reset without a full board power cycle, catching issues that cold boot alone can mask:
  * **Link Width/Speed Downgrades:** Verifies that link speed and width remain unchanged after link retraining rather than silently degrading.
  * **Reset & Rebind Integrity:** Confirms configuration space IDs stay valid (non-`0xFFFF`) and the kernel driver rebinds cleanly.
  * **AER Error Deltas:** Checks `aer_dev_correctable`, `aer_dev_nonfatal`, and `aer_dev_fatal` counters so subtle signal-integrity or retraining glitches are flagged immediately for validation engineers to inspect.   

## Technical Details (`--stress-pci`)

When `--stress-pci` is passed, each `pci-device` node defined in the active board YAML executes two additional subtests:

- **`<device>.pci_link_retention`**: Verifies `current_link_speed` and `current_link_width` sysfs attributes and reads PCI configuration space (`config`) to confirm valid Vendor and Device IDs (non-`0xFFFF`).
- **`<device>.pci_reset_recovery`**: Triggers a device reset by writing `1` to the endpoint's sysfs `reset` attribute, allows link retraining (`0.5s`), and verifies:
  - Driver rebinding (`driver` symlink present in sysfs)
  - Link speed and width retention (`post_speed == pre_speed`, `post_width == pre_width`)
  - Valid post-reset PCI Vendor/Device IDs
  - Non-increasing Advanced Error Reporting (`AER`) counters across `aer_dev_correctable`, `aer_dev_nonfatal`, and `aer_dev_fatal`

## Hardware & Test Environment

- **Target Platform**: Raspberry Pi Compute Module 4 (BCM2711, ARM64) on CM4 IO Board
- **PCIe Endpoint**: M.2 NVMe SSD over PCIe Gen 2 x1
- **Verification**:
  - Functional validation on target ARM64 hardware
  - Patch formatting and style verification via `scripts/checkpatch.pl` (`0 errors`)

## Usage

Run from `tools/testing/selftests/devices/probe` on the target board (root privileges required for sysfs `reset` writes):

```bash
# Standard device discovery and driver binding check
sudo python3 ./test_discoverable_devices.py

# Include PCIe link retention and reset recovery stress checks
sudo python3 ./test_discoverable_devices.py --stress-pci

# Linux-Kernel-kselftest-devices-probe-Raspberry-Pi-CM4-Support-PCIe-Stress-Extension
Linux Kernel `kselftest` (`devices/probe`) — Raspberry Pi CM4 Support &amp; PCIe Stress Extension
```

## PCIE Stress test 
* ![PCIE_stress_test](./doc/PCIE_stress.png)

