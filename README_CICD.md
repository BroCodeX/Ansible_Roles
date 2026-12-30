# GitLab CI/CD

[.gitlab-ci.yml](.gitlab-ci.yml) запускает выбранный Ansible-плейбук в стадиях `check` и `deploy`. Обе задачи подключаются к указанным хостам; `check` использует `--check --diff` и не гарантирует поддержку check mode всеми ролями.

## Требования

- Доступный GitLab Runner с тегом `docker_infra` и образ `$CI_REGISTRY/bro-infra/docker-images/ansible:main-latest`.
- Собственный inventory в checkout CI или по пути, доступному job. По умолчанию используется `inventory/hosts.yaml`, которого в этом репозитории нет.
- Файловые CI/CD-переменные `ANSIBLE_SSH_PRIVATE_KEY` и `SSH_KNOWN_HOSTS`: файлы должны содержать соответственно base64-кодированный SSH-ключ и base64-кодированный known_hosts.
- При `has_vault: true` — путь в `ANSIBLE_VAULT_PASSWORD_FILE` к доступному job файлу с паролем Ansible Vault.

## Параметры pipeline

| Input | По умолчанию | Назначение |
|---|---|---|
| `playbook` | `hardening` | Один из `hardening`, `base`, `web`, `containers`, `logging`, `vault`, `backup`, `devops` |
| `limit` | `all` | Ограничение хостов или групп |
| `tags` | `all` | Теги Ansible |
| `extra_args` | пусто | Дополнительные аргументы Ansible |
| `has_vault` | `false` | Добавить `--vault-password-file` |
| `inventory_path` | `inventory/hosts.yaml` | Путь к inventory |
| `playbooks_path` | `playbooks` | Каталог плейбуков |

`n8n.yml` существует, но `n8n` пока отсутствует в списке допустимых значений `playbook` в CI. Для него используйте локальный запуск из [README роли](roles/n8n/README.md) или предварительно измените pipeline.

## Порядок запуска

1. В GitLab откройте **CI/CD → Pipelines → Run pipeline**, выберите ветку и задайте inputs, включая доступный inventory и ограничение `limit`.
2. Для web-pipeline запустите job `check` вручную и изучите результат. Job `deploy` зависит от `check` и запускается вручную.
3. В merge request в default branch `check` запускается автоматически; `deploy` для merge request не предусмотрен. На default branch обе задачи доступны вручную.

Job выполняет `ansible-galaxy install -r requirements.yml`; отсутствующие коллекции или Python-зависимости конкретной роли должны быть доступны в CI-образе. Не передавайте секреты через `extra_args`: job выводит аргументы Ansible в лог.
