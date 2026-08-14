<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Configuration Capture and Reproduction

```text
Ansible installs role -> engineer configures prototype -> PowerShell captures state
-> JSON/YAML -> AI + human review -> Ansible role -> fresh deployment -> validation
```

Ansible does not automatically record GUI clicks. Native management interfaces capture the resulting configuration. Captured state must be reviewed before becoming desired state, and reproducibility is proven only on a fresh system.
