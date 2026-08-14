<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# On-Premises Lab Architecture

## Repository-centered operating model

The private ICM repository is the authoritative knowledge layer. Context states concise facts; architecture explains design; manifests express structured state; automation makes deterministic changes; validation compares expected and actual state; troubleshooting retains evidence and lessons.

```mermaid
flowchart TD
    ICM[Git Repository / ICM] --> A[Architecture]
    ICM --> C[Configuration and Manifests]
    ICM --> T[Troubleshooting History]
    A --> Agent[AI or Human Operator]
    C --> Agent
    T --> Agent
    Agent --> Models[Replaceable Model or Tool]
    Models --> Automation[Packer / Ansible / PowerShell]
    Automation --> Environment[Deployable Environment]
    Environment --> Validation[Validation]
    Validation --> T
```

## Infrastructure layers

- Windows host: VMware Workstation, Packer, Git, and authoring tools.
- Image layer: generic RHEL 9.8 and Windows Server base systems; large VM artifacts remain external.
- Control layer: ANSIBLE-01, a deployed RHEL 9.8 Ansible control-node clone.
- Configuration layer: Ansible roles/playbooks and PowerShell discovery, validation, and operations.
- Planned service layer: AD DS/DNS, offline root and issuing PKI, IIS web tier, Pode application/API tier, SQL, Redis, and a Windows client.
- Knowledge layer: context, architecture, manifests, build guides, validation, and retained troubleshooting.

The planned VMnet1 `10.0.10.0/24` network and planned service systems are not deployed state. See [examples/network-plan.example.yml](examples/network-plan.example.yml).

## Configuration lifecycle

```mermaid
flowchart TD
    Base[Generic base image] --> Baseline[Ansible baseline]
    Baseline --> Role[Install role]
    Role --> Manual[Manual engineering prototype]
    Manual --> Capture[PowerShell discovery/capture]
    Capture --> State[Reviewed JSON/YAML state]
    State --> Refine[Human + AI refine Ansible]
    Refine --> Fresh[Fresh deployment]
    Fresh --> Verify[Configuration validation]
    Verify --> Repro[Reproducible configuration]
```

Ansible does not record GUI clicks. Native Windows interfaces capture resulting configuration for review before it becomes desired state.

## Private/public publication

```mermaid
flowchart LR
    Private[Private operational ICM\nAuthoritative] --> Engine[Allowlist + sanitize + scan + hash]
    Engine --> Public[Public working tree\nSanitized projection]
    Public --> Review[Human review]
    Review --> Commit[Manual public commit/push]
```

The publisher never performs two-way synchronization, public commits, pushes, repository creation, pull requests, or releases.
