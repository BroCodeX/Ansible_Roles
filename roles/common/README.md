Ansible Role: Common
=========

Роль описывает настройку базовых параметров сервера:
- установка базовых пакетов
- смена таймзоны
- параметры sysctl
- параметры ulimit
- установка цвета для промпта

Requirements
------------

Роль под debian - based дистрибутивы

Role Variables
--------------
| Variable | Description |
| --- | --- |
| upgrade_all | обновить все пакеты |
| base_packages | список пакетов для установки |
| set_timezone| сменить таймзону |
| tz_name | имя таймзоны |
| sysctl_parameters| параметры sysctl |
| set_ulimit | установить лимиты из файла |

Role Tags
----
| Tag | Level | Description |
| --- | --- | --- |
| common | all | общий |
| packages | install | установка пакетов |
| upgrade_all | install | обновить все пакеты |
| tz | tz | установка таймзоны |
| sysctl | sysctl | установка параметров sysctl |
| ulimit | config | установка параметров ulimit |
| etc_hosts | etc_hosts | записи `/etc/hosts` |
| swap | swap | настройка swap |
| s3cmd | s3cmd | установка и конфигурация s3cmd |

Dependencies
------------

Нет

Example Playbook
----------------

```yaml
- hosts: "{{ host }}"
  gather_facts: true
  become: true
  roles:
    - common
```
Роль включена в `playbooks/base.yml` для группы `base_hosts`. Перед запуском задайте `INVENTORY` и `TARGET` как путь к inventory и имя хоста.

```bash
ansible-playbook -i "$INVENTORY" playbooks/base.yml --limit "$TARGET" --tags common --check --diff
```
