<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Validate Environment Workflow

1. Read expected state from context, inventory, manifests, and architecture.
2. Select non-destructive connectivity and configuration checks.
3. Capture actual state without secrets.
4. Compare expected and actual state and classify deviations.
5. Record command/tool, scope, evidence, and outcome.
6. Update manifests only after review; record failures in troubleshooting.

Connectivity includes SSH, WinRM, DNS, and TCP services. Configuration includes hostnames, networking, Windows roles/services, AD/DNS health, IIS, and CA state. CIS/STIG compliance is deferred.
