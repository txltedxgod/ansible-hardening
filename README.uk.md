# ansible-hardening

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/ansible-hardening/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/ansible-hardening/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Роль Ansible та приклад плейбуку для базового захисту (hardening) серверів **Debian / Ubuntu**: налаштування OpenSSH, брандмауер UFW, захист від перебору Fail2ban та параметри ядра/мережі через sysctl.

## Ключові особливості

- **Чітка структура на Jinja** — основні компоненти зосереджені в `defaults/ (main.yml)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CFG[Шаблони та змінні] --> TOOL[IaC / Валідація CLI]
    TOOL --> INFRA[Цільове середовище]
```

## Структура проєкту

```text
defaults/ (main.yml)
handlers/ (main.yml)
playbook.yml
requirements.yml
tasks/ (fail2ban.yml, main.yml, ssh.yml, sysctl.yml...)
templates/ (99-security.conf.j2, jail.local.j2, sshd_config.j2)
```

## Швидкий старт

```bash
ansible-galaxy collection install -r requirements.yml
```

## Тестування

```bash
ANSIBLE_ROLES_PATH=.. ansible-playbook -i "localhost," --syntax-check playbook.yml
```

## Ліцензія

[MIT](LICENSE)
