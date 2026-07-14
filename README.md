# ansible-foreman-katello-alma

![Ansible](https://img.shields.io/badge/Ansible-2.16%2B-EE0000?logo=ansible&logoColor=white)
![AlmaLinux](https://img.shields.io/badge/AlmaLinux-9-0D597F?logo=almalinux&logoColor=white)
![Foreman](https://img.shields.io/badge/Foreman-3.19-3D8AC9?logoColor=white)
![Katello](https://img.shields.io/badge/Katello-4.21-2E7D32)
![Proxmox VE](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)

Deploys **Foreman 3.19 + Katello 4.21** on an AlmaLinux 9 Proxmox VM: host provisioning,
Puppet/Ansible reporting, remote execution, and content management (repo sync, content views,
lifecycle environments, subscription/patch management). Bare-metal install via
`foreman-installer --scenario katello` — Foreman terminates its own TLS on 443 and Pulp 3
serves content there too, so there is no reverse proxy and no container tier. EL9 sibling of
`ansible-foreman-debian` (Katello is not packaged for Debian).

Roles: `proxmox_vm`, `foreman`, `fail2ban`, `foreman_backup`, plus `acidnetworks.base_el`
(baseline + nftables firewall) and `acidnetworks.hardening_el` (runs last; SELinux stays
enforcing).

## Requirements

- AlmaLinux 9 GenericCloud template on Proxmox → set `pve_template_vmid`.
- **6 vCPU / 24 GB RAM / 200 GB disk** (20 GB RAM is the Katello floor; `/var/lib/pulp` grows
  ~30 GB per synced OS).
- `direnv allow`, or `export ANSIBLE_CONFIG=$PWD/ansible.cfg`.
- `ansible-galaxy collection install -r requirements.yml`.
- Deploy key: `ssh-keygen -t ed25519 -f files/ssh/foreman-deploy`.

## Secrets

    cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
    # set vault_foreman_admin_password (openssl rand -base64 24)
    ansible-vault encrypt inventory/group_vars/all/vault.yml

## Deploy

Set your target under `foreman_servers` in `inventory/hosts.yml` and `foreman_domain` in
`inventory/group_vars/all/main.yml`; the FQDN must resolve to the host. First Katello install
takes 20–40 min.

    # existing AlmaLinux 9 host
    ansible-playbook -i inventory/hosts.yml site.yml --ask-vault-pass

    # provision the VM on Proxmox first
    ansible-playbook -i inventory/hosts.yml site.yml -e provision_vm_enabled=true --ask-vault-pass

## Local Vagrant

    ansible-galaxy collection install ../ansible-base-el ../ansible-hardening-el --force
    vagrant up
    ansible-playbook -i inventory/vagrant.yml site.yml

## Configuration

Everything lives in `inventory/group_vars/all/main.yml`:

- `foreman_release` / `katello_release` — must be a matching pair.
- `foreman_plugins` / `foreman_proxy_plugins` — enabling a flag installs and configures the
  plugin (Katello itself comes from the `katello` scenario, not a flag).
- `firewall_allow_tcp` — `80, 443, 8000, 8140, 9090` (smart proxy on 9090). SSH stays on
  `management_cidrs`.
- `foreman_backup_enabled` — nightly `foreman-maintain backup offline`.
- `pve_*` — Proxmox target and VM sizing.
