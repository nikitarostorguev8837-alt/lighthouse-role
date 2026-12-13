# LightHouse role

Роль скачивает статические файлы [LightHouse](https://github.com/VKCOM/lighthouse), публикует их через Nginx и управляет службой веб-сервера.

## Требования

- Ubuntu 22.04;
- Ansible 2.10 или новее;
- доступ управляемого узла к GitHub и репозиториям Ubuntu.

Nginx и tar устанавливаются задачами роли. После развёртывания LightHouse доступен по адресу `http://<IP-хоста>/`. Подключение к серверу ClickHouse указывается пользователем в интерфейсе LightHouse.

## Параметры

Параметры из `defaults/main.yml` можно переопределить в inventory или playbook.

| Переменная | Значение по умолчанию | Назначение |
|---|---|---|
| `lighthouse_version` | `master` | Ветка LightHouse для скачивания |
| `lighthouse_install_dir` | `/var/www/lighthouse` | Каталог статических файлов |
| `lighthouse_listen_port` | `80` | Порт Nginx |
| `lighthouse_server_name` | `_` | Имя сервера Nginx |
| `lighthouse_service_name` | `nginx` | Имя службы веб-сервера |
| `lighthouse_service_state` | `started` | Требуемое состояние службы |
| `lighthouse_service_enabled` | `true` | Автозапуск службы |
| `lighthouse_web_user` | `www-data` | Владелец каталога |
| `lighthouse_web_group` | `www-data` | Группа владельца каталога |

В `vars/main.yml` находятся URL архива и служебные пути к файлам.

## Обработчики

`Restart Nginx` перезапускает веб-сервер после изменения его конфигурации или включения сайта.

## Пример использования

```yaml
- name: Install LightHouse
  hosts: lighthouse
  become: true
  roles:
    - role: lighthouse
```

Переопределение порта:

```yaml
- name: Install LightHouse
  hosts: lighthouse
  become: true
  vars:
    lighthouse_listen_port: 8080
  roles:
    - role: lighthouse
```
