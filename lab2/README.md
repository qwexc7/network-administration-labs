# Лабораторная работа №2. Логирование и мониторинг Nextcloud

## Цель работы

Цель работы — развернуть в Docker тестовый сервис Nextcloud, настроить сбор его логов и мониторинг состояния, а затем отобразить полученные данные в Grafana.

В работе используются Nextcloud, Loki, Promtail, Zabbix, PostgreSQL и Grafana.

## 1. Подготовка Docker Compose

В файле [docker-compose.yml](docker-compose.yml) были описаны семь сервисов: Nextcloud, Loki, Promtail, Grafana, PostgreSQL для Zabbix, сервер Zabbix и его веб-интерфейс.

Основные версии образов:

| Компонент | Образ |
|---|---|
| Nextcloud | `nextcloud:29.0.6` |
| Loki | `grafana/loki:2.9.0` |
| Promtail | `grafana/promtail:2.9.0` |
| Grafana | `grafana/grafana:11.2.0` |
| PostgreSQL | `postgres:15` |
| Сервер Zabbix | `zabbix/zabbix-server-pgsql:ubuntu-6.4-latest` |
| Веб-интерфейс Zabbix | `zabbix/zabbix-web-nginx-pgsql:ubuntu-6.4-latest` |

Для обращения к сервисам с компьютера настроены следующие порты:

| Сервис | Порт на компьютере | Порт в контейнере |
|---|---:|---:|
| Nextcloud | 8080 | 80 |
| Loki | 3100 | 3100 |
| Grafana | 3000 | 3000 |
| Сервер Zabbix | 10051 | 10051 |
| Веб-интерфейс Zabbix | 8082 | 8080 |

PostgreSQL не публикует порт на компьютере: Zabbix подключается к нему внутри Docker-сети по имени `postgres-zabbix`.

Для Nextcloud, Grafana, базы Zabbix и позиции чтения Promtail настроены Docker volumes. Том `nc-data` подключён к Nextcloud по пути `/var/www/html/data`, а к Promtail — по пути `/opt/nc_data` в режиме только для чтения. Благодаря этому сборщик получает доступ к тому же файлу, в который Nextcloud записывает события.

Для PostgreSQL настроен `healthcheck` с командой `pg_isready`. Сервер и веб-интерфейс Zabbix запускаются после успешной проверки готовности базы данных. Для контейнеров Zabbix явно задана платформа `linux/amd64`.

## 2. Настройка Promtail

В файле [promtail_config.yml](promtail_config.yml) были указаны путь к логам Nextcloud, метка для их поиска и адрес Loki:

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /var/lib/promtail/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: nextcloud
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```

Promtail читает файлы с расширением `.log` из общего тома и отправляет записи в Loki. Метка `job=nextcloud_logs` используется при выборе логов в Grafana.

Файл `positions.yaml` хранит положение чтения, чтобы при перезапуске Promtail мог продолжить обработку файла с сохранённой позиции.

## 3. Запуск сервисов

Перед запуском конфигурация была проверена командой:

```bash
docker compose config --quiet
```

Затем сервисы были запущены, а их состояние проверено:

```bash
docker compose up -d
docker compose ps -a
```

После запуска все семь контейнеров находились в состоянии `Up`. У PostgreSQL и веб-интерфейса Zabbix также отображался статус `healthy`.

![Запущенные контейнеры лабораторной работы](screenshots/01-containers-running.png)

## 4. Инициализация Nextcloud

Веб-интерфейс Nextcloud был открыт по адресу `http://localhost:8080`. После создания учётной записи администратора и завершения установки стала доступна главная страница сервиса.

![Главная страница Nextcloud после установки](screenshots/02-nextcloud-initialized.png)

Наличие записей в файле логов было проверено командой:

```bash
docker exec nextcloud tail -n 5 /var/www/html/data/nextcloud.log
```

В файле присутствовали JSON-записи с временем события, уровнем сообщения, приложением и описанием. Среди них были сообщения первоначальной настройки и предупреждения об обращении к локальному адресу.

![Записи в файле nextcloud.log](screenshots/03-nextcloud-logs.png)

## 5. Проверка сбора логов

Для проверки работы Promtail были просмотрены его логи:

```bash
docker compose logs --tail=100 promtail
```

В выводе присутствовали строки:

```text
Seeked /opt/nc_data/nextcloud.log
tail routine: started
```

Они подтверждают, что Promtail обнаружил файл Nextcloud и начал его чтение. Получение записей через Loki было дополнительно проверено в Grafana.

![Обнаружение и чтение файла логов в Promtail](screenshots/04-promtail-logs.png)

## 6. Настройка доверенного имени Nextcloud

Zabbix обращается к Nextcloud внутри Docker-сети по имени `nextcloud`. Это имя было добавлено в список доверенных доменов:

```bash
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value="nextcloud"
```

После изменения список был проверен:

```bash
docker exec -u www-data nextcloud php occ config:system:get trusted_domains
```

В результате в нём присутствовали `localhost:8080` и `nextcloud`.

![Доверенные домены Nextcloud](screenshots/05-nextcloud-trusted-domains.png)

## 7. Импорт шаблона Zabbix

Веб-интерфейс Zabbix был открыт по адресу `http://localhost:8082`. Для входа использовалась учётная запись `Admin` с паролем `zabbix`.

В разделе `Data collection → Templates → Import` был импортирован файл [template.yml](template.yml) с шаблоном `Test ping template`.

Шаблон содержит один элемент данных `Nextcloud: ping service` типа `HTTP_AGENT` с ключом `nextcloud.ping`. Он выполняет запрос:

```text
http://{HOST.HOST}/status.php
```

Из ответа извлекается поле `maintenance` с помощью JSONPath `$.body.maintenance`. Затем значение `false` заменяется на `healthy`, а `true` — на `unhealthy`.

Триггер `Nextcloud is in maintenance mode` имеет уровень `DISASTER` и срабатывает при последнем значении `unhealthy`:

```text
last(/Test ping template/nextcloud.ping)="unhealthy"
```

Для восстановления настроено отдельное выражение:

```text
last(/Test ping template/nextcloud.ping)="healthy"
```

![Импортированный шаблон Zabbix](screenshots/6-zabbix-template.png)

## 8. Добавление хоста Nextcloud

В разделе `Data collection → Hosts → Create host` был создан хост со следующими параметрами:

| Параметр | Значение |
|---|---|
| Host name | `nextcloud` |
| Visible name | `Nextcloud` |
| Templates | `Test ping template` |
| Host groups | `Applications` |
| Enabled | Включено |

Интерфейс агента не добавлялся, поскольку элемент данных использует HTTP-запросы. Макрос `{HOST.HOST}` подставляет техническое имя хоста, поэтому запрос направляется на `http://nextcloud/status.php`.

![Настройки хоста Nextcloud в Zabbix](screenshots/07-zabbix-host-settings.png)

В разделе `Monitoring → Latest data` для хоста Nextcloud появилось значение `healthy`. Это подтверждает, что HTTP-проверка выполняется и поле режима обслуживания обрабатывается правильно.

![Получение значения healthy в Zabbix](screenshots/08-zabbix-healthy.png)

## 9. Проверка срабатывания и восстановления триггера

Для проверки мониторинга был включён режим обслуживания Nextcloud:

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --on
```

![Включение режима обслуживания Nextcloud](screenshots/09-maintenance-enabled.png)

После очередной проверки Zabbix получил значение `unhealthy`. В разделе `Monitoring → Problems` появилась проблема `Nextcloud is in maintenance mode` с уровнем `Disaster`.

![Срабатывание триггера Zabbix](screenshots/10-zabbix-problem.png)

Затем режим обслуживания был выключен:

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

![Выключение режима обслуживания Nextcloud](screenshots/11-maintenance-disabled.png)

После следующей проверки значение вернулось к `healthy`, а проблема перешла в состояние `RESOLVED`. Для просмотра закрытой проблемы использовался фильтр `Recent problems`.

![Восстановление после выключения режима обслуживания](screenshots/12-zabbix-resolved.png)

В этой проверке `healthy` означает, что режим обслуживания выключен. Проверка одного поля `maintenance` не оценивает все функции Nextcloud.

## 10. Установка плагина Zabbix для Grafana

Для подключения Zabbix к Grafana первоначально была выполнена команда из методических указаний:

```bash
docker exec -it grafana grafana cli plugins install alexanderzobnin-zabbix-app
docker restart grafana
```

![Первоначальная установка плагина Zabbix](screenshots/13-grafana-zabbix-plugin.png)

Команда без указания версии установила плагин `6.12.0`. При открытии источника данных в Grafana `11.2.0` настройки не отображались, а тип источника показывался как `undefined`.

Для диагностики были выполнены команды:

```bash
docker exec grafana grafana cli plugins ls
docker logs --tail=100 grafana
```

В логах присутствовала ошибка `404` при запросе `/@grafana/runtime/unstable`. Для устранения несовместимости была установлена версия плагина `4.6.1`:

```bash
docker exec grafana grafana cli plugins remove alexanderzobnin-zabbix-app
docker exec grafana grafana cli plugins install alexanderzobnin-zabbix-app 4.6.1
docker restart grafana
```

После обновления страницы настройки источника данных стали доступны. Плагин был включён в разделе `Administration → Plugins and data → Plugins`.

## 11. Подключение источников данных Grafana

Grafana была открыта по адресу `http://localhost:3000`. В разделе `Connections → Data sources` были добавлены два источника данных.

Для Loki указан адрес:

```text
http://loki:3100
```

Проверка `Save & test` завершилась успешно.

![Успешное подключение Loki к Grafana](screenshots/14-grafana-loki-connected.png)

Для Zabbix были заданы следующие параметры:

| Параметр | Значение |
|---|---|
| Name | `Zabbix` |
| URL | `http://zabbix-front:8080/api_jsonrpc.php` |
| Username в Zabbix API details | `Admin` |
| Password в Zabbix API details | `zabbix` |

Проверка подключения Zabbix также завершилась успешно.

![Успешное подключение Zabbix к Grafana](screenshots/15-grafana-zabbix-connected.png)

В обоих случаях использовались внутренние имена и порты контейнеров, поскольку запросы выполняются из Grafana внутри Docker-сети.

## 12. Просмотр данных в Explore

В разделе `Explore` был выбран источник Zabbix и настроен запрос:

| Поле | Значение |
|---|---|
| Query type | `Text` |
| Group | `Applications` |
| Host | `Nextcloud` |
| Item | `Nextcloud: ping service` |

В результате появилась таблица истории значений. В ней виден переход `healthy → unhealthy → healthy`, соответствующий включению и выключению режима обслуживания.

![История состояния Nextcloud из Zabbix в Grafana](screenshots/16-grafana-zabbix-data.png)

Для просмотра логов был выбран источник Loki. В режиме `Builder` настроен фильтр `job = nextcloud_logs`, которому соответствует запрос LogQL:

```logql
{job="nextcloud_logs"}
```

Период был увеличен до `Last 7 days`, чтобы включить записи, созданные при первоначальном запуске Nextcloud. В результате отобразились семь записей из его файла логов.

![Просмотр логов Nextcloud через Loki](screenshots/17-grafana-loki-logs.png)

Наличие этих записей в Grafana подтверждает работу всей цепочки: Nextcloud записывает события в файл, Promtail читает его и отправляет записи в Loki, а Grafana запрашивает и отображает полученные данные.

## 13. Создание дашборда состояния

Для отображения состояния Nextcloud был создан отдельный дашборд с панелью `Stat`. Источником данных выбран Zabbix, а запрос использует элемент `Nextcloud: ping service`.

В панели настроено отображение последнего непустого значения — `Last (not null)`. Для фона выбран режим `Background Solid` и добавлены преобразования значений:

| Исходное значение | Отображаемый текст | Цвет |
|---|---|---|
| `healthy` | Работает | Зелёный |
| `unhealthy` | Обслуживание | Красный |

Панель получила название `Состояние Nextcloud`. При выключенном режиме обслуживания отображалась зелёная плашка с текстом `Работает`.

![Дашборд состояния Nextcloud](screenshots/18-dashboard-zabbix.png)

## 14. Создание дашборда логов

Для просмотра событий был создан второй дашборд `Nextcloud — логи` с панелью `Логи Nextcloud` типа `Table`.

В качестве источника данных выбран Loki, в запросе указан фильтр `job = nextcloud_logs`, а период установлен в `Last 7 days`. Таблица показывает время и содержимое записей, а также служебные поля результата запроса.

![Дашборд с таблицей логов Nextcloud](screenshots/19-dashboard-loki.png)

## 15. Фильтрация логов

В разделе `Explore` был проверен поиск по содержимому сообщений. К фильтру `job = nextcloud_logs` в режиме `Builder` добавлена операция `Line contains` со значением `local access rules`.

Получившийся запрос:

```logql
{job="nextcloud_logs"} |= "local access rules"
```

До фильтрации отображались семь записей. После применения условия осталось шесть записей, содержащих указанную фразу. Запись без этой фразы перестала отображаться, при этом исходные логи не изменялись и не удалялись.

![Фильтрация логов по содержимому сообщения](screenshots/20-loki-filtered-logs.png)

## 16. Ответы на вопросы

### Чем SLO отличается от SLA?

SLO (Service Level Objective) — целевой показатель качества работы сервиса. Например, доля успешных запросов должна составлять не менее 99,9% за месяц.

SLA (Service Level Agreement) — соглашение между поставщиком сервиса и заказчиком. Оно определяет обязательства по уровню обслуживания и последствия их нарушения, например компенсацию.

Таким образом, SLO задаёт целевой уровень качества, а SLA закрепляет обязательства перед заказчиком. Внутренний SLO может быть строже показателей, обещанных в SLA.

### Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальный бэкап сохраняет изменения с момента предыдущего резервного копирования. Для восстановления нужны последняя полная копия и вся последующая цепочка инкрементальных копий до нужного момента.

Дифференциальный бэкап сохраняет изменения с момента последнего полного резервного копирования. Для восстановления нужны полная копия и последняя подходящая дифференциальная копия.

Например, если полная копия создана в воскресенье, то инкрементальная копия во вторник содержит изменения после копии понедельника, а дифференциальная — все изменения после воскресенья.

Инкрементальные копии обычно меньше, но требуют обработки цепочки при восстановлении. Дифференциальные копии растут до следующего полного бэкапа, зато восстановление требует меньше копий.

### В чём разница между мониторингом и observability?

Мониторинг отслеживает заранее выбранные показатели и условия: состояние сервиса, время ответа, загрузку ресурсов или возникновение определённой ошибки. Он помогает обнаружить известные проблемы.

Observability, или наблюдаемость, — способность понимать внутреннее состояние системы по доступным данным о её работе. Для этого используются метрики, логи, трассировки и их совместный анализ. Такой подход помогает исследовать причины проблем, в том числе тех, для которых заранее не была настроена отдельная проверка.

В этой работе Zabbix отслеживал поле `maintenance` и сообщал о его изменении, а логи Nextcloud в Loki позволяли изучать конкретные события. Grafana предоставила интерфейс для просмотра обоих источников. Распределённая трассировка в работе не настраивалась.

## Вывод

В ходе лабораторной работы был развёрнут стенд из семи контейнеров. Promtail обеспечил сбор файловых логов Nextcloud и их отправку в Loki, а Zabbix — периодическую проверку режима обслуживания сервиса.

Были проверены получение значения `healthy`, срабатывание триггера при включении режима обслуживания и автоматическое закрытие проблемы после его выключения. В Grafana подключены источники Loki и Zabbix, просмотрены логи и история состояний, созданы два дашборда: цветная плашка состояния и таблица логов. Дополнительно проверена фильтрация записей по содержимому сообщения.
