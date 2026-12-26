# Ansible Vault

Не храните пароли, токены и приватные ключи в открытом виде в Git.

Создать зашифрованный файл переменных:

```bash
ansible-vault create inventory/group_vars/vault.yml
```

Пример содержимого зашифрованного файла:

```yaml
vault_example_secret: "replace-with-a-secret"
```

Запуск playbook с запросом пароля Vault:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Для данного проекта секреты не требуются для базовой настройки. Этот пример
показывает безопасный способ добавления секретных переменных при расширении роли.
Не добавляйте пароль Vault в репозиторий.
