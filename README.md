# Автоматизация обеспечения безопасности Linux с помощью Ansible

**Студент:** Самулевич Полина Викторовна
**Группа:** СДП-КБ-231
**GitHub:** polinasam2006

## Описание проекта

Проект предназначен для автоматизации выбранных мер обеспечения безопасности операционных систем Linux на основе рекомендаций CIS Benchmark.

Поддерживаемые тестовые платформы:
- Debian 12;
- AlmaLinux 9.

Роль `linux_hardening` содержит общие задачи настройки SSH, параметров ядра, аудита, системных служб и прав доступа, а также отдельные задачи для платформозависимых компонентов: APT и DNF, unattended-upgrades и dnf-automatic, UFW и firewalld. Состояние AppArmor и SELinux проверяется отдельно.

Проект является учебной реализацией выбранного набора мер hardening и не заявляет о полном соответствии систем всем требованиям CIS Benchmark.

## Структура проекта

```text
linux-hardening-ansible/
├── ansible.cfg
├── site.yml
├── requirements.yml
├── inventory/
├── roles/
│   └── linux_hardening/
└── vault/
```

## Требования

- Ansible Core;
- SSH-доступ к целевым виртуальным машинам;
- пользователь с правами sudo;
- Debian 12 и/или AlmaLinux 9;
- коллекции `ansible.posix` и `community.general`.

## Подготовка

Установите необходимые коллекции:

```bash
ansible-galaxy collection install -r requirements.yml
```

Укажите адреса виртуальных машин и пользователя в `inventory/hosts.ini`.

Проверьте доступность узлов:

```bash
ansible linux_servers -m ping
```

Проверьте синтаксис playbook:

```bash
ansible-playbook site.yml --syntax-check
```

## Запуск

На всех узлах:

```bash
ansible-playbook site.yml --ask-become-pass
```

Только на Debian 12:

```bash
ansible-playbook site.yml --limit debian --ask-become-pass
```

Только на AlmaLinux 9:

```bash
ansible-playbook site.yml --limit almalinux --ask-become-pass
```

Отдельные функциональные блоки можно запускать по тегам, например:

```bash
ansible-playbook site.yml --tags ssh
ansible-playbook site.yml --tags sysctl
ansible-playbook site.yml --tags audit
```

## Проверка идемпотентности

Выполните playbook повторно и сравните итоговые счётчики `changed`, `failed` и `unreachable`:

```bash
ansible-playbook site.yml
ansible-playbook site.yml
```

При неизменной конфигурации повторный запуск должен завершаться без новых изменений, кроме отдельно обоснованных случаев.

## Безопасность и ограничения

- Перед запуском проверьте настройки на тестовой виртуальной машине и сделайте снимок системы.
- Межсетевой экран по умолчанию не включается: `hardening_manage_firewall: false`. Перед включением проверьте SSH-доступ и необходимые входящие соединения.
- Парольная SSH-аутентификация по умолчанию не отключается, чтобы избежать потери доступа до настройки ключей.
- AppArmor и SELinux не отключаются ролью.
- Для применения в production-среде требуется дополнительная проверка и адаптация параметров.
- Пример использования Ansible Vault приведён в `vault/README.md`. Не храните пароли и ключи в открытом виде в Git.



