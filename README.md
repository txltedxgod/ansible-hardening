# ansible-hardening

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/ansible-hardening/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/ansible-hardening/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Ansible role and sample playbook for baseline security hardening of **Debian / Ubuntu** Linux servers: OpenSSH configuration, UFW firewall rules, Fail2ban intrusion prevention, and sysctl kernel/network tuning.

## Highlights

- **Focused Jinja codebase** — structured around `defaults/ (main.yml)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CFG[Templates & Variables] --> TOOL[IaC / Validation CLI]
    TOOL --> INFRA[Target Environment]
```

## Project layout

```text
defaults/ (main.yml)
handlers/ (main.yml)
playbook.yml
requirements.yml
tasks/ (fail2ban.yml, main.yml, ssh.yml, sysctl.yml...)
templates/ (99-security.conf.j2, jail.local.j2, sshd_config.j2)
```

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml
```

## Testing

```bash
ANSIBLE_ROLES_PATH=.. ansible-playbook -i "localhost," --syntax-check playbook.yml
```

## License

[MIT](LICENSE)
