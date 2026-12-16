# ansible-hardening

[English](README.md) · [Українська](README.uk.md)

> Production-ready Linux OS security baseline, SSH hardening, UFW firewall, fail2ban, and TCP BBR kernel tuning **Ansible Role**.

[![Ansible](https://img.shields.io/badge/Ansible-2.15%2B-EE0000?style=flat-square&logo=ansible)](https://ansible.com)
[![Linux](https://img.shields.io/badge/OS-Ubuntu%20%7C%20Debian%20%7C%20RHEL-FCC624?style=flat-square&logo=linux)](https://kernel.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

`#ansible` `#security-hardening` `#linux` `#devops` `#sysadmin` `#ssh-hardening` `#fail2ban` `#kernel-tuning`

---

## Applied Hardening Modules

1. **SSH Hardening:**
   - Disables password authentication & root logins.
   - Enforces Ed25519/RSA public key auth and strict auth attempt limits.
2. **UFW Firewall:**
   - Default deny incoming, allow outgoing.
   - Only opens explicitly allowed service ports.
3. **Fail2ban Intrusion Prevention:**
   - Automatic banning of brute-force SSH attacks with systemd journal inspection.
4. **Kernel Sysctl Optimization:**
   - SYN-flood protection, reverse-path spoofing filtering, disabled ICMP redirects.
   - TCP BBR congestion control and socket buffer sizing for high-throughput networking.

## Quick Usage

```bash
# Run hardening playbook
ansible-playbook -i inventory.ini playbook.yml --check
ansible-playbook -i inventory.ini playbook.yml
```
