<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Hyper-V Internal-Switch Connectivity Troubleshooting

## Purpose

Use this sequence when a Hyper-V guest cannot communicate with its Windows host through an Internal virtual switch. Start with read-only evidence. Recreating a switch interrupts attached guests and removes its host-side adapter configuration, so it is a last-stage remediation rather than a first diagnostic step.

## Expected behavior

An Internal switch connects the host and attached guests at Layer 2. It does not supply DHCP by itself, so an APIPA address in `169.254.0.0/16` is expected when no DHCP service is reachable. For an isolated baseline test, use temporary addresses from a dedicated non-overlapping subnet and omit gateway and DNS settings unless the test requires them.

## 1. Verify host addressing

```powershell
Get-NetIPAddress `
    -InterfaceAlias 'vEthernet (<internal-switch>)' `
    -AddressFamily IPv4
```

Confirm the host adapter uses the intended test prefix and has no unintended default gateway.

## 2. Verify VM attachment and VLAN mode

```powershell
Get-VMNetworkAdapter -VMName '<vm-name>' |
    Select-Object VMName, SwitchName, Status, MacAddress

Get-VMNetworkAdapterVlan -VMName '<vm-name>'
```

Confirm that the running VM is attached to the intended switch, its adapter reports a healthy state, and its VLAN mode matches the design. Compare the MAC address reported by Hyper-V with the address visible inside the guest.

## 3. Inspect neighbor resolution

```powershell
Get-NetNeighbor `
    -InterfaceAlias 'vEthernet (<internal-switch>)' `
    -AddressFamily IPv4
```

For same-subnet communication, an unresolved link-layer address and an `Unreachable` neighbor state point to an ARP or Layer-2 failure. An ICMP firewall rule cannot repair failed ARP resolution.

Inside a Windows guest:

```powershell
Get-NetAdapter | Select-Object Name, Status, MacAddress, LinkSpeed
Get-NetIPConfiguration
arp -a
```

## 4. Rule out overlapping prefixes

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength
```

Do not attach two active host interfaces to the same IP prefix unless the routing design explicitly accounts for it. Hyper-V, VMware, VPN, physical, and container interfaces can otherwise create ambiguous local routing.

## 5. Interpret directional tests

- If neither peer resolves the other's MAC address, stay focused on Layer 2: switch state, VM attachment, VLAN mode, and virtual adapters.
- If one peer can ping the other, Layer-2 forwarding and basic IP addressing work. Investigate the receiving system's firewall policy for the failing direction.
- If ARP resolves but neither ping succeeds, inspect addressing, routes, firewall profiles, and scoped rules before assuming a switch defect.

## Controlled switch recreation

Capture current state before considering a rebuild:

```powershell
Get-VMSwitch -Name '<internal-switch>'

Get-VMNetworkAdapter -All |
    Where-Object SwitchName -EQ '<internal-switch>'

Get-NetIPAddress -InterfaceAlias 'vEthernet (<internal-switch>)'
```

Preview supported actions and document the exact guests, addresses, VLAN settings, and rollback commands. An approved rebuild must:

1. Stop or safely disconnect affected guests.
2. Remove and recreate only the intended switch.
3. Restore the host-side address.
4. Reconnect every intended guest and restore VLAN settings.
5. Validate ARP before changing firewall policy.

Do not copy destructive commands from another environment without resolving every target.

## Firewall validation after Layer 2 works

Once one direction succeeds, inspect the destination's effective Windows Firewall profile and rules. If an ICMPv4 echo rule is authorized for testing, restrict its profile and remote-address scope to the lab network where practical. Validate it, then manage it through configuration automation or remove it when testing ends.

## Reusable findings

1. APIPA is normal on an isolated Internal switch without DHCP.
2. Same-subnet `Destination host unreachable` can reflect unresolved ARP rather than blocked ICMP.
3. Validate host addressing, attachment, VLAN mode, guest MAC identity, and subnet overlap before rebuilding.
4. An unresolved neighbor entry separates a Layer-2 failure from a normal echo-request policy failure.
5. After connectivity works in one direction, check the receiving firewall before rebuilding networking again.

## Provenance

Sanitized and generalized from a resolved Hyper-V incident dated 2026-08-14. The source case confirmed that rebuilding a malfunctioning Internal switch restored ARP and guest-to-host connectivity; a scoped guest firewall rule then restored reverse-direction ICMP. System names, addresses, MAC addresses, screenshots, and private topology details were removed.
