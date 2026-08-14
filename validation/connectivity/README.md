<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# Ansible Connectivity and Discovery Validation

Use this procedure to prove that the Ansible control node can reach, authenticate to, execute modules on, and collect facts from both Linux and Windows managed nodes. Run it only against systems listed in the authoritative private inventory and within the approved lab scope.

The examples intentionally contain no private environment values. Documentation-only addresses use the reserved `192.0.2.0/24` range, and credentials are requested at runtime. Do not copy observed addresses, usernames, passwords, tokens, private paths, or raw discovery output into this file or the public projection.

## Prerequisites

On the control node, verify Ansible and Python, then work from the repository's Ansible directory:

```bash
ansible --version
python3 --version
cd <repository>/ansible
```

Install the declared collections before validation:

```bash
ansible-galaxy collection install -r requirements.yml
```

Confirm SSH access to Linux and WinRM configuration on Windows independently before diagnosing Ansible. Windows targets require the `ansible.windows` collection and a Python WinRM dependency supported by the control-node installation.

## Local inventory

Keep the real inventory in an ignored, operator-controlled file or in an approved external inventory source. The following is a documentation example only:

```ini
[linux]
linux_example ansible_host=192.0.2.20 ansible_user=automation

[windows]
windows_example ansible_host=192.0.2.10

[windows:vars]
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore
```

Do not add `ansible_password` or other secrets to inventory. For an initial interactive test, supply the SSH password with `--ask-pass` when needed and the Windows password as a temporary extra variable prompted without echo:

```bash
read -rsp 'Windows password: ' WINDOWS_PASSWORD
printf '\n'
ansible windows -i <private-inventory> -m ansible.windows.win_ping \
  -e "ansible_user=<windows-user>" \
  -e "ansible_password=${WINDOWS_PASSWORD}"
unset WINDOWS_PASSWORD
```

Shell variables used this way exist only for the current session and must be cleared immediately. For repeatable automation, use Ansible Vault or an approved credential provider; keep the vault password and decrypted output outside Git. WinRM over HTTP with NTLM is suitable only for the isolated initial lab test. Use HTTPS and certificate validation for environments that require stronger transport protection.

## Connectivity checks

Resolve target values from the private inventory rather than copying them into documentation.

```bash
getent hosts <linux-host>
getent hosts <windows-host>
ping -c 4 <linux-host>
ping -c 4 <windows-host>
nc -zv <linux-host> 22
nc -zv <windows-host> 5985
ssh <linux-user>@<linux-host>
```

ICMP proves only basic IP reachability. TCP 22 or 5985 proves that the service port is reachable. Neither proves that authentication or remote module execution succeeds.

## Ansible module validation

Run the platform-specific ping modules:

```bash
ansible linux -i <private-inventory> -m ansible.builtin.ping
ansible windows -i <private-inventory> -m ansible.windows.win_ping
```

Provide Windows credentials with the non-echoing temporary-variable method above or Ansible Vault. The `--ask-pass` option is intended for SSH and may not populate the WinRM password.

A successful result contains `"ping": "pong"`. It proves the complete execution path:

```text
Ansible -> SSH -> Python -> Linux module
Ansible -> WinRM -> PowerShell -> Windows module
```

## Repeatable playbook

Store the following as `ansible/playbooks/validation/connectivity.yml` when the playbook structure is implemented:

```yaml
---
- name: Validate Linux connectivity
  hosts: linux
  gather_facts: false
  tasks:
    - name: Validate Linux module execution
      ansible.builtin.ping:

- name: Validate Windows connectivity
  hosts: windows
  gather_facts: false
  tasks:
    - name: Validate Windows module execution
      ansible.windows.win_ping:
```

Validate syntax before execution:

```bash
ansible-playbook -i <private-inventory> playbooks/validation/connectivity.yml --syntax-check
ansible-playbook -i <private-inventory> playbooks/validation/connectivity.yml
```

Success requires every in-scope host to report `unreachable=0` and `failed=0`.

## Discovery validation

After connectivity succeeds, verify fact gathering without publishing raw output:

```bash
ansible linux -i <private-inventory> -m ansible.builtin.setup
ansible windows -i <private-inventory> -m ansible.windows.setup
```

Use filters or targeted read-only commands when full facts are unnecessary:

```bash
ansible linux -i <private-inventory> -m ansible.builtin.setup \
  -a 'filter=ansible_distribution*'
ansible linux -i <private-inventory> -m ansible.builtin.command \
  -a 'ip route'
ansible windows -i <private-inventory> -m ansible.windows.win_shell \
  -a 'Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion,CsName'
```

Ad-hoc `command` and `win_shell` invocations may report `changed` even though these examples are read-only. In a retained validation playbook, set `changed_when: false` on those tasks.

Before using discovery output as retained evidence, review it for addresses, DNS configuration, serial numbers, installed software, account names, paths, and other environment-specific data. Store unsanitized evidence only in the approved private evidence location outside the public publishing allowlist. Publish summaries or redacted examples instead of raw facts.

## Evidence and success criteria

Record the date, inventory revision or commit, Ansible version, target aliases, check performed, pass/fail result, and a pointer to private evidence. Do not record credentials or copy complete command output into public documentation.

The connectivity milestone is complete when:

- authorized Linux and Windows targets resolve and expose only the expected management ports;
- manual SSH and WinRM prerequisites are confirmed;
- Linux `ansible.builtin.ping` and Windows `ansible.windows.win_ping` return `pong`;
- fact gathering succeeds for both operating systems; and
- retained evidence has been reviewed and stored according to its sensitivity.

Record the milestone as `ICM-MILESTONE-01: Multi-OS Ansible Management Validated`. A successful validation does not authorize Active Directory deployment or any other configuration change.

## Failure triage

- `UNREACHABLE`: check inventory resolution, routing, firewall rules, port reachability, credentials, and connection-plugin settings.
- SSH failure: test `ssh -vv` manually and confirm the remote Python interpreter.
- WinRM failure: confirm the listener, authentication method, transport, firewall scope, and control-node WinRM dependency.
- Module failure after authentication: inspect the module error, remote runtime, permissions, and collection version.
- Fact-gathering failure: retry the platform setup module directly and reduce the request to a targeted fact or read-only command.

Keep troubleshooting output private until it has been reviewed and sanitized.
