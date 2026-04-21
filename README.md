# Dell 3060 Force Power

When Dell OptiPlex 3060 Micro PCs are racked in a cluster and powered from a shared 20V PSU rather than the original Dell charger, the BIOS cannot read the OneWire EEPROM it expects on the OEM barrel connector. Dell's firmware interprets this as an underpowered or unrecognized adapter and defensively locks the CPU to 800 MHz with turbo boost disabled — effectively crippling performance.

This Ansible playbook deploys a lightweight systemd oneshot service across all nodes that restores normal CPU clocks and re-enables turbo boost at every boot by writing directly to Intel MSRs:

- **MSR `0x1A0`** — clears the HWP (Hardware P-States) power throttle imposed by the BIOS
- **MSR `0x1FC`** — masks off the lock bit to allow P-state changes
- **`intel_pstate/no_turbo`** — re-enables turbo boost via the kernel's pstate driver

# Requirements

- Arch Linux (uses `pacman` for package installation)
- Intel CPU with `intel_pstate` driver

# Usage

```bash
ansible-playbook force_power.yml -i your-inventory
```

The service runs early in boot (`sysinit.target`) before any workloads start, so nodes come up at full clock speed with no manual intervention.
