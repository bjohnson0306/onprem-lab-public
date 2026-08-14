<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Ansible

Ansible is the configuration-management layer for systems created from generic VMware base images. `ANSIBLE-01`, a RHEL 9 VM, is the intended control node.

The control-node image keeps RHEL's system Python intact and provides the lab toolchain in `/opt/ansible-venv`. Invoke `ansible`, `ansible-playbook`, and `ansible-galaxy` from that virtual environment. Collections are installed under `/opt/ansible-collections` and resolved through `/etc/ansible/ansible.cfg`. The authoritative pinned collection set is `requirements.yml`; the Packer build consumes the same file so image contents and repository automation cannot drift silently.

Use this area for:

- inventories under `inventories/`, beginning with the `lab/` environment;
- shared and host-specific variables under `group_vars/` and `host_vars/`;
- reusable, idempotent roles under `roles/`;
- orchestration under `playbooks/`;
- explicitly managed collection dependencies in `requirements.yml` and `collections/`.
- versioned, hash-verified offline update payload metadata under `artifacts/`; large MSU/CAB files remain workspace-local and Git-ignored.

Prefer fully qualified module names, purpose-built modules, handlers for restarts, least privilege, check-mode support where practical, and validation tasks. Keep task logic separate from variables. Test changes against the lab inventory before treating them as approved.

Do not store plaintext secrets in inventory or variable files. Encrypted variable data may use Ansible Vault, but vault passwords must be supplied externally and must never enter Git. Add collections only when an actual playbook or role requires them, pin every version, and rebuild/validate the control-node image after changing the dependency files.

Windows update playbooks must validate OS applicability and payload hashes before installation, serialize hosts, handle required reboots, and verify the resulting build. Review Microsoft release health and known issues immediately before deployment; creating a patch set does not authorize applying it to running systems.
