# Ansible Roles

Роли и плейбуки для базовой настройки серверов, hardening, контейнеров, веб-сервисов, логирования и резервного копирования.

## Документация

| Документ | Содержание |
|---|---|
| [README_Roles.md](README_Roles.md) | Роли и плейбуки |
| [README_Hardening.md](README_Hardening.md) | Hardening и его последствия |
| [README_CICD.md](README_CICD.md) | Параметры и ограничения GitLab CI/CD |
| [Роль n8n](roles/n8n/README.md) | PostgreSQL, reverse proxy, секреты и восстановление |
| [CHANGELOG.md](CHANGELOG.md) | История изменений |

## Требования

- Ansible с поддержкой используемых модулей и коллекций; требования зависят от выбранных ролей. Минимальную общую версию репозиторий не фиксирует.
- SSH-доступ к целевым хостам и права `become`. По умолчанию в [ansible.cfg](ansible.cfg) задан пользователь `ansible`.
- Собственный inventory: каталог `inventory/` в репозиторий не включён. Задайте путь через `-i` и определите нужные группы и переменные.
- Galaxy-зависимости из [requirements.yml](requirements.yml); дополнительные коллекции и Python-библиотеки устанавливаются по требованиям конкретной роли. Например, для n8n нужна `community.docker` на controller и Docker Compose на целевом хосте.

```bash
ansible-galaxy install -r requirements.yml
```

## Плейбуки

| Плейбук | Группы inventory | Назначение |
|---|---|---|
| [hardening.yml](playbooks/hardening.yml) | `all` | SSH, сеть, аудит, политики паролей и обновления |
| [base.yml](playbooks/base.yml) | `base_hosts` | Базовая конфигурация, пользователи, firewalld |
| [web.yml](playbooks/web.yml) | `caddy_hosts` | Caddy |
| [containers.yml](playbooks/containers.yml) | `docker_hosts`, `ldap_hosts` | Docker, Compose и LDAP |
| [n8n.yml](playbooks/n8n.yml) | `n8n` | n8n, PostgreSQL, runner и Nginx или Caddy |
| [logging.yml](playbooks/logging.yml) | `elastic_hosts`, `vector_hosts` | Elastic Stack и Vector |
| [vault.yml](playbooks/vault.yml) | `vault_hosts` | HashiCorp Vault |
| [backup.yml](playbooks/backup.yml) | `vault_hosts`, `mongodb_hosts` | Резервные копии Vault и MongoDB |
| [devops.yml](playbooks/devops.yml) | `ops_hosts` | DevOps-инструменты и Kubernetes-манифесты |

## Запуск

Задайте `INVENTORY` и `TARGET` как путь к своему inventory и имя целевого хоста. До применения проверьте состав группы, переменные и diff; check mode может не поддерживаться отдельными задачами.

```bash
ansible-playbook -i "$INVENTORY" playbooks/web.yml --limit "$TARGET" --check --diff
```

```bash
ansible-playbook -i "$INVENTORY" playbooks/web.yml --limit "$TARGET" --diff
```

Секреты храните в Ansible Vault или внешнем хранилище. Роли firewall, SSH, пользователей и reverse proxy могут изменить доступ к хосту или действующую конфигурацию; проверяйте их отдельно перед применением.
