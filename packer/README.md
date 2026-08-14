<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Packer Images

Packer is used only to construct generic, reusable VMware base images. The initial image projects are:

- `windows-server-2025/`
- `rhel9/`

Generated image artifacts, installation media, caches, and running virtual machines remain outside Git. Templates must reference externally supplied inputs and credentials; they must not embed secrets.

## Windows Server 2025 base image

The eventual Windows Server base may include only broadly reusable components such as the operating system, VMware Tools, updates, PowerShell, automation prerequisites, temporary bootstrap capability, cleanup, and Sysprep/generalization.

It must not include domain membership, application or server roles, permanent automation credentials, or known reusable passwords. Temporary bootstrap capability must be removed or neutralized before the image is published.

## RHEL 9 base image

The RHEL 9 image should likewise contain only the operating system, VMware integration, updates, generic automation prerequisites, cleanup, and image generalization appropriate to the platform.

For the Ansible control-node variant, keep the RHEL system Python intact and place the pinned control-node runtime in a dedicated virtual environment. Install only declared, reusable troubleshooting utilities and collections. Inventory, permanent addressing, credentials, and environment-specific roles remain post-image configuration.

Domain controllers, SQL Server, IIS, Redis, and other workload identities are not base-image variants. Do not create `dc-base`, `sql-base`, `iis-base`, or `redis-base`. Apply those responsibilities later through Ansible roles to instances created from generic images.
