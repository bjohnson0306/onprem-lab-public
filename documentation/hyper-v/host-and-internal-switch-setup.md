<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Hyper-V Host and Internal-Switch Setup

## Purpose

This guide describes a reviewable pattern for configuring a small Windows Hyper-V host, an isolated Internal virtual switch, and a reusable Windows Server baseline. Values are examples only; inventory and approve the target environment before making changes.

Feature installation, switch creation, address assignment, VM creation, and firmware changes alter host state. Begin with read-only discovery and retain a rollback plan.

## Read-only inventory

```powershell
systeminfo

Get-WindowsOptionalFeature -Online |
    Where-Object FeatureName -Match 'Hyper-V|VirtualMachinePlatform|HypervisorPlatform' |
    Select-Object FeatureName, State

Get-VMSwitch
Get-VMHost | Select-Object VirtualMachinePath, VirtualHardDiskPath

Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength
```

Confirm:

- The Windows edition and hardware support Hyper-V.
- Existing VM and virtual-disk paths have sufficient capacity.
- Existing virtual switches are understood.
- The proposed lab prefix does not overlap a physical, VPN, VMware, container, or other virtual adapter.

If `systeminfo` says a hypervisor is detected, Windows may omit the individual Hyper-V requirement lines because the hypervisor is already active. Windows Hypervisor Platform is not required solely to run Hyper-V; enable it only when another approved application requires that API.

## Storage separation

Keep active machines separate from reusable baselines and installation media:

```text
<hyper-v-root>\
|-- active-vms\
`-- baselines\
```

- Active storage contains each VM's configuration, checkpoints, and writable disks.
- Baseline storage contains neutral reusable disks and checksum-verified installation media.
- Never allow multiple permanent VMs to modify the same baseline VHDX.
- Keep ISO, VHDX, checkpoint, and VM-state artifacts outside Git.

## Internal virtual switch

An Internal switch provides Layer-2 connectivity between the Windows host and attached guests. It does not automatically provide DHCP, DNS, routing, NAT, or physical-LAN access.

Preview switch creation:

```powershell
New-VMSwitch -Name '<internal-switch>' -SwitchType Internal -WhatIf
```

After approved creation, Windows adds `vEthernet (<internal-switch>)`. Assign it an address from a dedicated non-overlapping subnet. Normally, leave its default gateway blank so the isolated interface does not compete with the host's normal default route.

```powershell
New-NetIPAddress `
    -InterfaceAlias 'vEthernet (<internal-switch>)' `
    -IPAddress '<host-lab-address>' `
    -PrefixLength <prefix-length> `
    -WhatIf
```

Configure DNS only when the lab design provides an intentional resolver. Leave the Hyper-V Default Switch under Windows management; do not rely on its address range remaining stable.

## Baseline VM pattern

Before VM creation, confirm host capacity, the switch name, the destination directory, and that the proposed disk does not already exist.

```powershell
New-VM `
    -Name '<baseline-vm>' `
    -Generation 2 `
    -MemoryStartupBytes 4GB `
    -NewVHDPath '<baseline-directory>\<baseline-vm>.vhdx' `
    -NewVHDSizeBytes 60GB `
    -SwitchName '<internal-switch>' `
    -WhatIf
```

Processor count, dynamic-memory limits, Secure Boot template, disk size, and installation media must match the guest OS and measured host capacity. A baseline should be patched and standardized but remain free of permanent server roles, machine identity, and environment-specific addressing.

Copy approved installation media locally and verify its checksum before attachment. A build should not depend on a workstation or file server remaining online.

## Routing and firewall boundary

Guests remain isolated unless the host is deliberately configured to route or translate traffic. Host forwarding, NAT, static routes, and firewall access are separate architecture and security decisions.

Document before implementation:

- source and destination networks;
- route ownership and return path;
- routed versus NAT behavior;
- permitted management sources and ports;
- firewall profiles and address scope;
- validation and rollback commands.

Do not disable the firewall or add unrestricted forwarding merely to make a test pass.

## Validation checklist

- Hyper-V features and active hypervisor state are confirmed.
- Storage locations exist outside Git and have sufficient capacity.
- The Default Switch remains Windows-managed.
- The custom switch reports type `Internal`.
- The host-side adapter has the intended prefix and no unintended default gateway.
- No active local interface has an overlapping prefix.
- Installation media is local and checksum-verified.
- Each permanent VM receives its own writable disk.
- Baselines return to neutral identity and network state before reuse.

For failure isolation, see [Internal-switch connectivity troubleshooting](internal-switch-connectivity-troubleshooting.md).

## Provenance

Sanitized and generalized from an operational Hyper-V setup record dated 2026-08-13. System names, addresses, MAC addresses, workstation paths, private share names, screenshots, and unimplemented routing details were removed.
