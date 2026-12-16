# ansible-hardening

[English](README.md) · [Українська](README.uk.md)

Ansible role and sample playbook for baseline security hardening of **Debian / Ubuntu** Linux servers: OpenSSH configuration, UFW firewall rules, Fail2ban intrusion prevention, and sysctl kernel/network tuning.

---

## Role Structure

```text
├── defaults/main.yml              # Default variables (SSH, UFW, sysctl, Fail2ban)
├── handlers/main.yml              # Service restart handlers (sshd, fail2ban, sysctl)
├── tasks/
│   ├── main.yml                   # Task orchestration with feature toggles
│   ├── ssh.yml                    # OpenSSH configuration deployment
│   ├── ufw.yml                    # UFW installation & port rules
│   ├── fail2ban.yml               # Fail2ban installation & jail config
│   └── sysctl.yml                 # Kernel & TCP sysctl tuning
├── templates/
│   ├── sshd_config.j2             # Hardened sshd_config (Debian/Ubuntu sftp path)
│   ├── jail.local.j2              # Fail2ban [sshd] jail template
│   └── 99-security.conf.j2        # Sysctl parameters (optional TCP BBR)
├── playbook.yml                   # Example playbook
└── requirements.yml               # Required Ansible Galaxy collections
```

## Requirements

- **Control node**: Ansible Core >= 2.15 and `community.general` collection (`>= 8.0.0`).
- **Target hosts**: Debian / Ubuntu Linux (uses `ufw` and `/usr/lib/openssh/sftp-server`).

Install the required collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configuration Variables

All defaults live in `defaults/main.yml`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `hardening_ssh_port` | `22` | SSH daemon listening port |
| `hardening_ssh_permit_root_login` | `"no"` | OpenSSH `PermitRootLogin` setting |
| `hardening_ssh_password_authentication` | `"no"` | OpenSSH `PasswordAuthentication` setting |
| `hardening_ssh_x11_forwarding` | `"no"` | Disable X11 forwarding |
| `hardening_ssh_max_auth_tries` | `3` | Maximum authentication attempts per connection |
| `hardening_ufw_enabled` | `true` | Enable/disable UFW configuration |
| `hardening_ufw_allow_ports` | `[22, 80, 443]` | TCP ports allowed through UFW |
| `hardening_sysctl_tcp_bbr` | `true` | Enable TCP BBR congestion control and `fq` qdisc |
| `hardening_fail2ban_enabled` | `true` | Enable/disable Fail2ban configuration |
| `hardening_fail2ban_bantime` | `3600` | Ban duration in seconds |
| `hardening_fail2ban_maxretry` | `5` | Max failed attempts before ban |

## Quick Start

Create an `inventory.ini` file with your target hosts, then run a dry-run (`--check`) from the parent directory or set `ANSIBLE_ROLES_PATH`:

```bash
# Syntax check without connecting to remote hosts
ANSIBLE_ROLES_PATH=.. ansible-playbook -i "localhost," --syntax-check playbook.yml

# Dry-run against your inventory
ANSIBLE_ROLES_PATH=.. ansible-playbook -i inventory.ini playbook.yml --check --diff

# Apply changes
ANSIBLE_ROLES_PATH=.. ansible-playbook -i inventory.ini playbook.yml
```

> **Note**: Ensure your SSH key is already authorized and `hardening_ssh_port` is included in `hardening_ufw_allow_ports` before applying to a remote server.

## License

[MIT](LICENSE)
