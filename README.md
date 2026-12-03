# build_system

Ansible playbooks for turning a freshly installed Linux server into a
consistently configured one. There is one playbook per OS family, and a
wrapper that picks the right one for each host:

| Playbook | Target |
|---|---|
| `build.yml` | Any supported host; runs one of the two below based on `ansible_os_family` |
| `build_redhat.yml` | Red Hat family (RHEL, AlmaLinux, Rocky, ...) |
| `build_ubuntu.yml` | Debian family (Ubuntu, Debian, ...) |

The playbooks configure an existing, SSH-reachable host. They do not create VMs.

## Status

**Work in progress: the build playbooks do not run yet.**

- Most of the roles the playbooks reference are not in this repository yet,
  so `--syntax-check` fails until they are added; see [Roles](#roles).
- `inventory.yml` and `requirements.yml` are empty placeholders.

The rest of this document describes the intended behaviour.

## What the playbooks do

1. **Preflight, on the control node**: check that `playbook_base_dir` is set,
   that the host's `options.yml` exists, and that the required collections are
   installed.
2. **Pre-tasks, on the target**: check the OS family, then configure:
   - SELinux mode (Red Hat, optional)
   - serial console and bootloader, with kernel auditing arguments
   - random number generator daemon (`rng-tools` on Red Hat, `rng-tools5` on Ubuntu)
   - timezone
   - process accounting (optional)
   - Plus, CRB and EPEL repositories (Red Hat, optional)
   - extra packages and a full package update
   - shell completion, history timestamps and sudoers
3. **Roles**: optional features, each enabled by a variable of the same name.
4. **Post-tasks**: persistent journald storage, man-page and `locate` database
   updates, and an SELinux relabel (Red Hat, optional).

## Requirements

- Ansible on the control node
- SSH access to the target, with sudo rights
- These collections:

```bash
ansible-galaxy collection install \
  ansible.posix community.docker community.general community.mysql containers.podman
```

The preflight check looks for collections in
`/home/ansible/.ansible/collections/ansible_collections` and
`/usr/share/ansible/collections`. If yours are elsewhere, change
`ANSIBLE_COLLECTIONS_PATH` in the playbooks.

## Setup

1. **Base directory**: `playbook_base_dir` in `group_vars/all/defaults.yml`
   defaults to `{{ playbook_dir }}`, the directory the playbook runs from.
   Change it only if the playbooks live somewhere other than the checkout.

2. **Inventory**: `ansible.cfg` uses `./inventory`, which is ignored by Git.
   Create it with your own hosts:

   ```ini
   [servers]
   myserver ansible_host=myserver.example.com
   ```

3. **Host options**: create `host_vars/<hostname>/options.yml`; see
   [Configuration](#configuration). The preflight checks that this file exists
   for every host matched by `myhostname`.

4. **Vault**: both playbooks load `vault.yml`, which is encrypted and cannot be
   read without its password. Replace it with your own:

   ```bash
   rm vault.yml
   ansible-vault create vault.yml
   ```

   `bashrc` contains a line that points Ansible at a password file:

   ```bash
   export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass.txt
   ```

   Files matching `.vault_pass*` are ignored by Git. Never commit one.

## Usage

Select the target with `myhostname`, a host or group. `build.yml` gathers
facts, then runs `build_redhat.yml` on Red Hat family hosts and
`build_ubuntu.yml` on Debian family hosts; other families fail. You can also
run either family playbook directly.

```bash
# Check the syntax
ansible-playbook build.yml --syntax-check -e myhostname=myserver

# Dry run
ansible-playbook build.yml -e myhostname=myserver --check

# Build
ansible-playbook build.yml -e myhostname=myserver
```

Each role has a tag matching its name, for use with `-t`.

The playbooks change bootloader and sudo configuration and update every
installed package. Try them on a disposable machine first.

## Configuration

Example `host_vars/myserver/options.yml`:

```yaml
---
system_timezone: Europe/Amsterdam
enable_epel: true
enable_crb: true
disable_ipv6: true
packages:
  - bash-completion
  - vim
epel_packages:
  - htop
install_epel: true
```

| Variable | Purpose |
|---|---|
| `system_timezone` | Timezone; required |
| `packages` | Extra packages to install |
| `install_accounting` | Install and start process accounting |
| `selinux_active` | Manage SELinux (Red Hat) |
| `selinux_mode` | SELinux mode, default `permissive` (Red Hat) |
| `enable_plus` | Enable the Plus repository (Red Hat) |
| `enable_crb` | Enable the CRB repository (Red Hat) |
| `enable_epel` | Enable the EPEL repository (Red Hat) |
| `install_epel` | Install `epel_packages` (Red Hat) |
| `epel_packages` | Packages to install from EPEL (Red Hat) |

### Roles

A role runs only when the variable of the same name is true.

| Role | In this repository |
|---|---|
| `disable_ipv6` | Yes |
| `harden_system` | No |
| `harden_network` | No |
| `harden_ssh` | No |
| `install_http` | No |
| `install_java` | No |
| `install_podman` | No |
| `install_postfix` | No |
| `install_wazuh_server` | No |
| `install_wazuh_client` | No |
| `install_rsnapshot` | No |

The repository also contains two early-stage roles that no playbook uses yet:
`authorized_keys` (install root's SSH public keys) and `docker` (so far it only
removes Podman).

## Repository layout

```text
.
├── ansible.cfg             Ansible settings
├── bashrc                  Vault password file environment variable
├── build.yml               Picks the build playbook by OS family
├── build_redhat.yml        Red Hat family build
├── build_ubuntu.yml        Debian family build
├── group_vars/all/         Defaults for all hosts
├── host_vars/<hostname>/   Per-host options
├── roles/                  Ansible roles
├── test.yml                Vault test; prints my_secret from vault.yml
└── vault.yml               Encrypted variables
```

## Security

- SSH host key checking is disabled in `ansible.cfg`. This is convenient when
  rebuilding machines, but removes protection against man-in-the-middle
  attacks. Enable it on untrusted networks.
- GitHub Actions runs [gitleaks](https://github.com/gitleaks/gitleaks) (secrets)
  and [KICS](https://github.com/Checkmarx/kics) (misconfiguration) on pushes and
  pull requests to `main`, and weekly.

## Licence

Copyright (C) 2026 Persephone Consulting BV

This program is free software, licensed under the GNU General Public License
version 3. It comes with no warranty. See [LICENCE](LICENCE) for the full text.
