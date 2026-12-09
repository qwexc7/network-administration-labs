# Лабораторная работа №3. Ansible + Caddy

## Цель работы

Цель работы — освоить автоматизацию установки и настройки программного обеспечения с помощью Ansible, развернуть веб-сервер Caddy, настроить HTTPS и логирование запросов.

Работа выполнялась локально в Ubuntu, установленной через WSL в Windows. Вместо публичного домена DuckDNS использовался `localhost` с локальным TLS-сертификатом Caddy.

## 1. Установка Ansible

Для подготовки окружения были установлены Python, pip и необходимые пакеты:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv curl
mkdir -p ~/ansible
cd ~/ansible
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install ansible
ansible --version
```

Ansible был установлен в отдельное виртуальное окружение Python. Проверка версии показала, что используется Ansible Core 2.22.1.

![Проверка версии Ansible](screenshots/01-ansible-version.png)

## 2. Настройка Ansible и проверка подключения

В рабочей директории был создан файл [ansible.cfg](ansible.cfg):

```ini
[defaults]
host_key_checking = false
inventory = inventory/hosts
```

В файле [inventory/hosts](inventory/hosts) была описана группа серверов `my_servers` с одним локальным хостом:

```ini
[my_servers]
local_server ansible_host=localhost
```

Подключение было проверено командой:

```bash
ansible my_servers -m ping -c local
```

Параметр `-c local` позволяет выполнять команды на локальной машине без подключения по SSH. Результат `SUCCESS` и ответ `pong` подтвердили работоспособность Ansible.

![Проверка подключения к локальному хосту](screenshots/02-ansible-ping.png)

## 3. Выполнение ad-hoc команд

Для проверки работы модулей Ansible был создан текстовый файл с помощью модуля `shell`, после чего проверено его содержимое:

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > $HOME/test.txt'
cat ~/test.txt
```

Затем файл был удалён с помощью модуля `file`:

```bash
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
cat ~/test.txt
```

В первом случае команда `cat` вывела `test_file_content`, а после удаления сообщила об отсутствии файла.

![Создание, проверка и удаление файла](screenshots/03-ad-hoc-file-operations.png)

## 4. Создание роли для установки Caddy

Для автоматической установки веб-сервера была создана роль `caddy_deploy`:

```bash
mkdir roles
cd roles
ansible-galaxy init caddy_deploy
sudo apt install -y tree
tree caddy_deploy
```

В результате была сформирована структура роли с директориями для задач, переменных, шаблонов и файлов.

![Структура роли caddy_deploy](screenshots/04-caddy-role-structure.png)

В файле [roles/caddy_deploy/tasks/main.yml](roles/caddy_deploy/tasks/main.yml) были описаны задачи установки необходимых пакетов, добавления репозитория и установки Caddy:

```yaml
---
- name: Install prerequisites
  apt:
    pkg:
      - debian-keyring
      - debian-archive-keyring
      - apt-transport-https
      - curl
      - gnupg
      - python3-debian

- name: Add Caddy repository
  deb822_repository:
    name: caddy-stable
    types:
      - deb
      - deb-src
    uris: https://dl.cloudsmith.io/public/caddy/stable/deb/debian
    suites: any-version
    components: main
    signed_by: https://dl.cloudsmith.io/public/caddy/stable/gpg.key
    state: present
  vars:
    ansible_python_interpreter: /usr/bin/python3

- name: Install Caddy webserver
  apt:
    name: caddy
    update_cache: yes
    state: present
```

Вместо модулей `apt_key` и `apt_repository` из методических указаний был использован `deb822_repository`, поскольку в установленной версии Ubuntu утилита `apt-key` отсутствует.

## 5. Запуск плейбука и проверка Caddy

В рабочей директории был создан плейбук [caddy_deploy.yml](caddy_deploy.yml):

```yaml
---
- name: Install and configure Caddy webserver
  hosts: my_servers
  connection: local
  become: true

  roles:
    - caddy_deploy
```

Параметр `become: true` используется для выполнения задач с повышенными правами, необходимыми для установки пакетов и управления сервисом.

Плейбук был запущен, после чего проверено состояние веб-сервера:

```bash
cd ~/ansible
ansible-playbook caddy_deploy.yml -K
systemctl status caddy --no-pager
```

Все задачи завершились успешно (`ok=4`, `failed=0`). Сервис Caddy находился в состоянии `active (running)`.

![Установка и запуск Caddy](screenshots/05-caddy-installed.png)

При переходе по адресу `http://localhost` в браузере Windows открылась стандартная страница Caddy.

![Стандартная страница Caddy](screenshots/06-caddy-default-page.png)

## 6. Настройка Caddyfile с помощью шаблона Jinja2

В файле [roles/caddy_deploy/templates/Caddyfile.j2](roles/caddy_deploy/templates/Caddyfile.j2) был создан шаблон конфигурации веб-сервера:

```jinja2
{{ domain_name }} {
    root * /usr/share/caddy
    file_server

    tls internal

    log {
        output file {{ log.file }}
        format json
        level {{ log.level }}
    }
}
```

Значения переменных были вынесены в файл [roles/caddy_deploy/vars/main.yml](roles/caddy_deploy/vars/main.yml):

```yaml
---
domain_name: localhost

log:
  file: /var/log/caddy/access.log
  level: "INFO"
```

Директива `tls internal` позволяет Caddy выпустить сертификат с помощью собственного локального центра сертификации. Для записи логов используется формат JSON.

В файл задач роли были добавлены создание директории логов, формирование конфигурационного файла из шаблона и перезагрузка сервиса:

```yaml
- name: Create log directory
  file:
    path: /var/log/caddy
    state: directory
    owner: caddy
    group: caddy
    mode: '0755'

- name: Create config file
  template:
    src: Caddyfile.j2
    dest: /etc/caddy/Caddyfile

- name: Reload with new config
  service:
    name: caddy
    state: reloaded
```

После повторного запуска плейбука была проверена сформированная конфигурация:

```bash
ansible-playbook caddy_deploy.yml -K
cat /etc/caddy/Caddyfile
```

Плейбук завершился без ошибок (`ok=7`, `failed=0`). В конфигурационном файле переменные шаблона были заменены заданными значениями.

![Применение конфигурации Caddy](screenshots/07-caddy-configured.png)

## 7. Проверка HTTPS

Для проверки защищённого соединения был выполнен запрос с указанием корневого сертификата локального центра сертификации Caddy:

```bash
sudo curl -I --cacert /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt https://localhost
```

В ответе получены статус `HTTP/2 200` и заголовок `server: Caddy`. Проверка TLS-сертификата прошла успешно.

![Проверка HTTPS через curl](screenshots/08-https-verification.png)

В браузере при открытии `https://localhost` появилось предупреждение о недоверенном сертификате, поскольку локальный центр сертификации Caddy не был добавлен в хранилище доверенных сертификатов браузера. Для локального сайта было добавлено исключение, после чего открылась стандартная страница Caddy по HTTPS.

![Страница Caddy по HTTPS](screenshots/09-caddy-https-page.png)

В отличие от примера в методических указаниях, публичный домен и общедоверенный сертификат не настраивались: проверка проводилась в локальном окружении.

## 8. Задание 1. Работа с файлами через плейбук

Для автоматизации создания, чтения, изменения и удаления файла был создан отдельный плейбук [file_operations.yml](file_operations.yml):

```yaml
---
- name: File operations
  hosts: my_servers
  connection: local
  gather_facts: false

  tasks:
    - name: Create test file
      copy:
        content: "test_file_content\n"
        dest: ~/test.txt

    - name: Read file content
      command: cat ~/test.txt
      register: file_content
      changed_when: false

    - name: Show file content
      debug:
        msg: "{{ file_content.stdout }}"

    - name: Change file content
      copy:
        content: "new_file_content\n"
        dest: ~/test.txt

    - name: Delete test file
      file:
        path: ~/test.txt
        state: absent
```

Модуль `copy` используется для создания файла и изменения его содержимого. Результат чтения сохраняется в переменную `file_content` и выводится с помощью модуля `debug`. Модуль `file` с параметром `state: absent` удаляет файл.

Плейбук был запущен следующими командами:

```bash
ansible-playbook file_operations.yml
ls ~/test.txt
```

Все пять задач выполнены успешно (`ok=5`, `changed=3`, `failed=0`). При чтении было выведено исходное содержимое файла, задача изменения завершилась со статусом `changed`, а команда `ls` подтвердила удаление файла.

![Результат выполнения плейбука работы с файлами](screenshots/10-file-operations-playbook.png)

## 9. Задание 2а. Расширение функционала Caddy

Вместо стандартной страницы Caddy была создана собственная HTML-страница в файле [roles/caddy_deploy/files/index.html](roles/caddy_deploy/files/index.html):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Lab 3</title>
</head>
<body>
    <h1>Hello world!</h1>
    <p>Ansible + Caddy</p>
</body>
</html>
```

В шаблон `Caddyfile.j2` была добавлена директива для передачи дополнительного HTTP-заголовка:

```caddyfile
header X-Lab "Ansible-Caddy"
```

В конец файла задач роли была добавлена установка собственной страницы:

```yaml
- name: Deploy custom web page
  copy:
    src: index.html
    dest: /usr/share/caddy/index.html
    mode: '0644'
```

После повторного запуска плейбука:

```bash
ansible-playbook caddy_deploy.yml -K
```

Все задачи завершились успешно (`ok=8`, `changed=3`, `failed=0`). Конфигурация Caddy была обновлена, стандартная страница заменена собственной.

![Выполнение плейбука с дополнительной задачей](screenshots/11-custom-page-deployed.png)

При открытии `https://localhost` отобразилась новая страница с текстом `Hello world!` и `Ansible + Caddy`.

![Собственная HTML-страница](screenshots/12-custom-web-page.png)

Наличие дополнительного заголовка было проверено командой:

```bash
sudo curl -I --cacert /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt https://localhost
```

В ответе присутствовали статус `HTTP/2 200`, заголовок `server: Caddy` и добавленный заголовок `x-lab: Ansible-Caddy`.

![Проверка дополнительного HTTP-заголовка](screenshots/13-custom-http-header.png)

## 10. Проверка логирования

Для проверки записи запросов в файл логов была выполнена команда:

```bash
sudo tail -n 3 /var/log/caddy/access.log
```

В файле присутствовали JSON-записи с методом запроса, адресом клиента, параметрами TLS, статусом ответа и HTTP-заголовками. Запросы к основной странице завершились со статусом `200`. Запрос к отсутствующему файлу `favicon.ico` завершился со статусом `404`.

![Записи запросов в логах Caddy](screenshots/14-caddy-access-logs.png)

## Вывод

В ходе лабораторной работы был установлен и настроен Ansible, проверено выполнение ad-hoc команд и создана роль для автоматической установки веб-сервера Caddy. С помощью шаблона Jinja2 и переменных настроены локальный HTTPS и запись логов в формате JSON.

Выполнены самостоятельные задания: создан плейбук для работы с текстовым файлом, развёрнута собственная HTML-страница и добавлен HTTP-заголовок. Работоспособность веб-сервера подтверждена запросами через браузер и curl, а также проверкой записей в файле логов.
