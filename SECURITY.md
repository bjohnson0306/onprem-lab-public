# Security

No secrets should exist in this repository. Example credentials use placeholders and real secrets must be supplied externally at runtime. Generated credential-bearing unattended-install files, private keys, tokens, VM artifacts, and operational runtime state are excluded.

Public managed content is an allowlisted, sanitized projection from a private operational source and is scanned before writing. Lab examples use non-production values and must not be interpreted as live infrastructure.

If sensitive data is found, stop publication, rotate or revoke the affected credential through its owning system, remove exposure using an approved process, and document the incident without reproducing the secret.
