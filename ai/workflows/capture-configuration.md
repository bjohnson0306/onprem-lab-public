<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Capture Configuration Workflow

```text
Role installation -> manual engineering configuration -> native discovery/capture
-> JSON/YAML -> human/AI review -> Ansible implementation -> fresh deployment
-> configuration validation
```

Ansible does not automatically record GUI clicks. PowerShell and Windows management interfaces capture resulting state. Captured observed state is evidence, not automatically authoritative desired state; review is required before automation.
