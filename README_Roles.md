# Роли и плейбуки

Роли hardening описаны в [README_Hardening.md](README_Hardening.md). Их переменные и переменные остальных ролей находятся в `roles/<имя>/defaults/`; при наличии README роли смотрите его для подробностей.

## Роли в плейбуках

| Роль | Плейбук | Назначение |
|---|---|---|
| [common](roles/common/README.md), [users](roles/users/README.md), [firewalld](roles/firewalld/README.md) | [base.yml](playbooks/base.yml) | Базовая конфигурация, пользователи и firewall |
| [caddy](roles/caddy/README.md) | [web.yml](playbooks/web.yml), [n8n.yml](playbooks/n8n.yml) | Установка и конфигурация Caddy |
| `geerlingguy.docker`, `docker-compose`, `ldap` | [containers.yml](playbooks/containers.yml) | Docker, проекты Compose, LDAP |
| [n8n](roles/n8n/README.md), [nginx](roles/nginx/README.md) или [caddy](roles/caddy/README.md) | [n8n.yml](playbooks/n8n.yml) | n8n с PostgreSQL и reverse proxy |
| [elastic_stack](roles/elastic_stack/README.md), `vector` | [logging.yml](playbooks/logging.yml) | Elastic Stack и Vector |
| `vault` | [vault.yml](playbooks/vault.yml) | HashiCorp Vault |
| [vault_backup](roles/vault_backup/README.md), [mongodb_backup](roles/mongodb_backup/README.md) | [backup.yml](playbooks/backup.yml) | Резервное копирование |
| `ops`, [k8s-manifest](roles/k8s-manifest/README.md) | [devops.yml](playbooks/devops.yml) | Инструменты и манифесты Kubernetes |

Дополнительные роли в `roles/`, в том числе [acl](roles/acl/README.md), [alertmanager](roles/alertmanager/README.md), `docker`, `minikube` и `netbird-client`, не подключены к перечисленным плейбукам автоматически. В частности, `containers.yml` использует внешнюю роль `geerlingguy.docker`, а не локальную `docker`.

## Перед применением

- Определите необходимые группы в собственном inventory и проверьте defaults и зависимости выбранных ролей. Секреты задавайте через Ansible Vault или внешнее хранилище.
- `docker-compose` по умолчанию включает очистку неуправляемых файлов в каталоге проекта; изучите `docker_compose_cleanup_unmanaged_enabled` и целевой каталог до запуска.
- Роли `users`, `firewalld`, Nginx и Caddy меняют доступ или конфигурацию сервисов. Используйте подходящий тестовый хост и проверьте diff.
- У `elastic_stack` распространение сертификатов между узлами не автоматизировано; см. [README роли](roles/elastic_stack/README.md).
