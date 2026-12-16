# ansible-hardening

[English](README.md) · [Українська](README.uk.md)

Роль Ansible та приклад плейбуку для базового захисту (hardening) серверів **Debian / Ubuntu**: налаштування OpenSSH, брандмауер UFW, захист від перебору Fail2ban та параметри ядра/мережі через sysctl.

---

## Структура ролі

```text
├── defaults/main.yml              # Змінні за замовчуванням (SSH, UFW, sysctl, Fail2ban)
├── handlers/main.yml              # Обробники перезапуску сервісів (sshd, fail2ban, sysctl)
├── tasks/
│   ├── main.yml                   # Оркестрація задач з урахуванням прапорців
│   ├── ssh.yml                    # Розгортання конфігурації OpenSSH
│   ├── ufw.yml                    # Встановлення UFW і правил портів
│   ├── fail2ban.yml               # Встановлення Fail2ban і конфігурація jail
│   └── sysctl.yml                 # Налаштування параметрів ядра та TCP
├── templates/
│   ├── sshd_config.j2             # Захищений sshd_config (шлях sftp для Debian/Ubuntu)
│   ├── jail.local.j2              # Шаблон Fail2ban для [sshd]
│   └── 99-security.conf.j2        # Параметри sysctl (опційний TCP BBR)
├── playbook.yml                   # Приклад плейбуку
└── requirements.yml               # Залежності Ansible Galaxy
```

## Вимоги

- **Керуючий вузол**: Ansible Core >= 2.15 та колекція `community.general` (`>= 8.0.0`).
- **Цільові сервери**: Debian / Ubuntu Linux (використовується `ufw` і шлях `/usr/lib/openssh/sftp-server`).

Встановіть необхідну колекцію:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Змінні конфігурації

Усі значення за замовчуванням визначені в `defaults/main.yml`:

| Змінна | За замовчуванням | Опис |
| :--- | :--- | :--- |
| `hardening_ssh_port` | `22` | Порт демона SSH |
| `hardening_ssh_permit_root_login` | `"no"` | Параметр OpenSSH `PermitRootLogin` |
| `hardening_ssh_password_authentication` | `"no"` | Параметр OpenSSH `PasswordAuthentication` |
| `hardening_ssh_x11_forwarding` | `"no"` | Вимкнути X11 forwarding |
| `hardening_ssh_max_auth_tries` | `3` | Максимум спроб автентифікації за з’єднання |
| `hardening_ufw_enabled` | `true` | Увімкнути або вимкнути налаштування UFW |
| `hardening_ufw_allow_ports` | `[22, 80, 443]` | Дозволені вхідні TCP-порти в UFW |
| `hardening_sysctl_tcp_bbr` | `true` | Увімкнути TCP BBR та `fq` qdisc |
| `hardening_fail2ban_enabled` | `true` | Увімкнути або вимкнути Fail2ban |
| `hardening_fail2ban_bantime` | `3600` | Тривалість блокування в секундах |
| `hardening_fail2ban_maxretry` | `5` | Кількість невдалих спроб до блокування |

## Швидкий старт

Створіть файл `inventory.ini` з вашими хостами та запустіть перевірку без змін (`--check`), вказавши `ANSIBLE_ROLES_PATH`:

```bash
# Перевірка синтаксису без підключення до віддалених серверів
ANSIBLE_ROLES_PATH=.. ansible-playbook -i "localhost," --syntax-check playbook.yml

# Пробний запуск (dry-run) проти інвентаря
ANSIBLE_ROLES_PATH=.. ansible-playbook -i inventory.ini playbook.yml --check --diff

# Застосування конфігурації
ANSIBLE_ROLES_PATH=.. ansible-playbook -i inventory.ini playbook.yml
```

> **Увага**: Перед застосуванням на віддаленому сервері переконайтеся, що ваш SSH-ключ уже додано, а `hardening_ssh_port` входить до `hardening_ufw_allow_ports`.

## Ліцензія

[MIT](LICENSE)
