# ICM AI-Assisted Infrastructure Lab

Vendor-agnostic, AI-assisted infrastructure deployment, configuration capture, validation, and troubleshooting using structured context, Packer, Ansible, PowerShell, and living documentation.

> **AI is replaceable. Context is persistent. Automation is deterministic. Git is the source of truth.**

This is not simply “AI generated some Ansible YAML.” It demonstrates infrastructure engineering + infrastructure-as-code + configuration management + documentation-as-code + configuration discovery + troubleshooting knowledge + AI-assisted operations + model portability.

## What the project demonstrates

- Packer constructs generic base systems.
- Ansible applies deterministic host and service configuration.
- PowerShell captures Windows configuration for review and reproduction.
- Validation compares expected and observed state.
- Troubleshooting histories preserve evidence, failed approaches, and lessons.
- Replaceable AI tools consume the same version-controlled repository context.

Current public status distinguishes verified OS-build stages from unresolved image generalization and keeps the planned `10.0.10.0/24` topology clearly labeled as demonstration/planned state.

Selected artifacts in this repository are generated from a private operational ICM repository through an allowlisted sanitization pipeline. The private repository remains authoritative. Public artifacts are sanitized projections intended for demonstration and reuse.

Start with [ARCHITECTURE.md](ARCHITECTURE.md), the [example inventory](examples/system-inventory.example.yml), [AI workflows](ai/README.md), and the [Server 2022 lifecycle case study](documentation/case-studies/windows-server-2022-image-lifecycle.md).
