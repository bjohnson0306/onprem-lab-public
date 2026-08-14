<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# PowerShell Configuration Discovery

Discovery scripts will capture reviewed evidence in JSON or YAML (CSV where appropriate). Do not treat captured state as desired state automatically.

Planned, intentionally small entry points:

- `capture-windows-base.ps1`: OS, hostname, roles/features, network/DNS, selected services, firewall, and registry state.
- `capture-ad.ps1`: forest/domain, levels, FSMO, OUs/groups, sites/subnets/links, DNS, GPO inventory and links.
- `capture-iis.ps1`: sites, pools, bindings, authentication, TLS, paths, logging, and URL Rewrite when present.
- `capture-adcs.ps1`: CA identity/type, CRL/AIA, templates, selected configuration, and publication settings.

Implementation is deferred until target roles exist and required output schemas can be validated.
