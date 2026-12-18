# MicroTurtles: API и модели текущей версии

Актуальная интерактивная схема — `/api/docs`, JSON-схема — `/api/openapi.json`; обе доступны администратору после входа. Большинство списочных методов возвращают массив. Исключения: `/api/bootstrap`, `/api/properties`, `/api/meters`, `/api/profile` возвращают объект с именованными полями.

## Авторизация и общие ответы

`GET /api/auth/status` доступен до входа: `{setup_required, authenticated, user}`. При первом запуске `POST /api/auth/setup` принимает `{username, password, display_name}` и создаёт единственного первого администратора. Повторная настройка возвращает 409. Пароль — 10–256 символов; логин — 3–80 символов латиницы, цифр, `. _ @ + -`.

`POST /api/auth/login {username,password}` создаёт серверную сессию в cookie `microturtles_session`; `POST /api/auth/logout` отзывает текущую сессию. `GET /api/auth/me` возвращает только публичный профиль. Общих паролей и заранее созданных аккаунтов нет.

Типовые ошибки: 401 — требуется вход; 403 — нет права на операцию; 404 — объект отсутствует или скрыт от данного пользователя; 409 — конфликт; 413 — слишком большой запрос; 422 — неверные данные/переход статуса. Секреты не возвращаются в ответах.

## Основные модели

| Модель | Основные поля |
|---|---|
| User | `id`, `username`, `display_name`, `role: admin/resident`, `active`, `location:{building_id,entrance,apartment}`; пароль принимается только при записи |
| Organization / Complex / Building | Иерархия организации, ЖК и дома. Дом содержит `address`, `organization_id`, `complex_id`, `entrances:[{number,name,apartments:[{number,floor}]}]` |
| Device | `id,name,kind,room,online`, `location:{building_id,entrance,apartment,floor,scope:apartment/common}`, `capabilities`, `state`, `common_access:{resident_read,resident_commands}`, `ujin`, `last_seen`, `last_seen_source` |
| Capability | `key,label,type:boolean/number/string,role:measurement/event/command/property,default,unit,min,max` |
| Rule | `id,name,description,owner_id,enabled,trigger,conditions,condition_mode:all/any,actions,cooldown_seconds,retries,on_error` |
| Action | `command:{device_id,signal,value}`; `notification:{target:resident/concierge,message}`; `delay:{seconds:0..300}` |
| Run | `id,rule_id,rule_name,trace_id,status,steps,duration_ms,manual,location,owner_id`; статусы включают `waiting` и `cancelled` для задержек |

`last_seen` и `last_seen_source` принадлежат серверу: редактирование формы не обновляет время связи. Импорт и восстановление очищают импортированные времена наблюдения. Подтверждение эмулятором и чтение Ujin обозначаются разными источниками; локальное наблюдение не доказывает связь с физическим оборудованием.

## Устройства, объекты и сценарии

| Методы | Доступ / назначение |
|---|---|
| `GET /api/bootstrap` | Профиль, доступные устройства и правила, события, запуски, уведомления, справочники `properties`, карта состояния `health`, статистика |
| `GET /api/properties` | Администратор — весь справочник; житель — собственные организация/ЖК/дом/подъезд/квартира |
| `POST /api/properties/{organizations,complexes,buildings}`; `PUT/DELETE /api/properties/<тип>/{id}` | Администратор; нельзя удалить расположение, на которое ссылаются устройства или жители |
| `GET /api/devices`, `GET /api/devices/{id}` | Чтение разрешённых устройств; основной список жителя содержит его квартиру |
| `GET /api/common-devices` | Отдельный список разрешённого общедомового оборудования |
| `POST /api/devices`, `PUT/DELETE /api/devices/{id}` | Конструктор администратора |
| `POST /api/devices/{id}/state {values,event_id?}`; `/online {online}` | Администратор: эмуляция состояния и доступности |
| `POST /api/devices/{id}/command {signal,value}` | Своя квартира либо конкретная общедомовая команда из `resident_commands`; сервер проверяет разрешение |
| `GET/POST /api/rules`; `GET/PUT/DELETE /api/rules/{id}`; `POST /api/rules/{id}/run` | Житель создаёт и изменяет только свои правила на устройствах своей квартиры. Правила администратора доступны ему только для чтения при разрешённых ссылках |
| `GET /api/rules/{id}/versions`; `POST /api/rules/{id}/rollback {version_id}` | Администратор: история и восстановление версии |
| `GET /api/events`, `/runs`, `/notifications`; `POST /api/notifications/read` | История с изоляцией квартиры и владельца; снимок расположения защищает старую историю после переноса устройства |
| `GET /api/stream` | Авторизованный SSE-сигнал об изменении видимой истории; сессия проверяется повторно |

Фильтры представления: `organization_id`, `complex_id`, `building_id`, `entrance`, `apartment`, `scope=all/apartment/common`. Они сужают данные, но не расширяют права пользователя. Администраторский выбор дома не является авторизацией от имени жителя.

Ответ команды содержит `command` с `status:local_confirmed`, `local_confirmed:true`, `platform_confirmed:false` и режимом интеграции. Это подтверждение исполнения локальным эмулятором. Интерфейс не должен объявлять команду подтверждённой Ujin только по изменившемуся локальному значению.

## Счётчики

`GET /api/meters` возвращает `{meters:[...]}`. Элемент содержит тип ресурса, единицу, показание, историю, свежесть, отклонения, расположение, доступность ручной передачи и признак синтетической истории. `POST /api/meters/{device_id}/readings {value,timestamp?,request_id?}` принимает разрешённое показание. Время передаётся ISO 8601 с часовым поясом; `request_id` позволяет исключать повторы. Чтение страницы не обновляет свежесть показаний.

Начальная семидневная история неподключённых демосчётчиков помечена синтетической; она не выдаётся за историю реального оборудования. Общедомовые счётчики доступны через отдельный контекст и разрешения.

## Инциденты и заявки

`GET /api/incidents` создаёт/обновляет проекцию неисправностей по фактическим состояниям эмуляторов. Поля: `id,device_id,title,code,location,location_label,priority,status,active,assignee_id,history`. Статусы: `open`, `acknowledged`, `in_progress`, `resolved`. Приоритеты: `critical/high/normal/low`.

Администратор использует `PATCH /api/incidents/{id}` с `{status?,priority?,assignee_id?,comment?}` и `POST /api/incidents/{id}/ack`. Активную причину нельзя закрыть как устранённую; исчезнувшая причина переводит инцидент в `resolved` и сохраняет историю. Исполнитель — активный администратор; отдельная неподтверждённая роль специалиста не создаётся.

`GET/POST /api/tickets`, `GET/PATCH /api/tickets/{id}` реализуют заявки. Создание: `{title,description,category,priority?,preferred_time?,device_id?,incident_id?,location?}`. Жителю расположение назначает сервер из профиля или разрешённого устройства. Администратор указывает расположение или ссылку на устройство/инцидент.

Статусы заявки: `new → in_progress/waiting → completed`, отмена `cancelled`; допустимы контролируемые повторные открытия. Приоритеты SLA: `urgent` — 1 час, `high` — 4 часа, `normal` — 24 часа, `low` — 72 часа. Это сроки локального прототипа, не обещание поставщика услуг. В ответе вычисляется `overdue`.

- `POST /api/tickets/{id}/comments {text,internal?}`: комментарии; служебные заметки скрыты от жителя.
- `POST /api/tickets/{id}/rating {rating:1..5,comment?}`: только владелец выполненной заявки.
- `POST /api/tickets/{id}/attachments {filename,content_type,data_base64}`: до 1 МБ, до 10 файлов в заявку; загрузка через авторизованный `GET /api/attachments/{id}`.
- `GET /api/specialists`: список доступных администраторов для назначения.

Житель видит только собственные заявки, комментарии, файлы и заказы. Заявки на общедомовое устройство сохраняют его расположение; они не приписываются произвольной квартире. Списки администратора учитывают фильтры объектов и `status/priority/assignee_id/category`.

## Новости, каталог и заказы

| Методы | Модель и поведение |
|---|---|
| `GET/POST /api/news`; `PUT/DELETE /api/news/{id}` | `title,body,status:draft/published/scheduled,publish_at,building_ids,priority:normal/important/urgent`. Запись — администратор. Житель не видит черновики, будущие публикации и другие дома |
| `POST /api/news/{id}/read` | Идемпотентная отметка чтения. Администратору — `read_count/recipient_count`, жителю — только `read_by_me` |
| `GET/POST /api/products`; `GET/PUT/DELETE /api/products/{id}` | Название, описание, категория, цена, остаток, изображение, характеристики, сценарии, совместимость Ujin, возможность/стоимость установки; запись — администратор |
| `POST /api/products/{id}/image` | Загрузка PNG/JPEG/WebP до 1 МБ. `GET /api/product-images/{id}` требует входа и доступа к активной карточке |
| `GET/POST /api/orders` | `{product_id,quantity:1..20,installation,comment}`. Сервер создаёт запрос на приобретение/установку, связанную заявку и локальный резерв остатка в одной транзакции |

Статус заказа `requested`, `payment_status:not_charged`, `stock_status:reserved_locally`: оплата не списывается, поставщику ничего не отправляется. Демопозиции и учебные цены отмечены `is_demo`. Метки совместимости: `emulator_only`, `requires_verification`, `verified` (утверждение администратора каталога, не автоматическая сертификация).

Рекомендации каталога используют состав устройств собственной квартиры и объясняют причину. Изображения допускают HTTPS или проверенные локальные пути; `javascript:`, `data:`, обходы `..` и HTML/SVG-загрузки не принимаются.

## Администрирование и профиль

- `GET/POST /api/users`, `PUT /api/users/{id}` — администратор; пароль только при записи. Нельзя отключить последнего активного администратора.
- `GET /api/audit` — журнал действий без сырых тел запросов, паролей, cookie и токенов.
- `GET/POST /api/backups`, `GET /api/backups/{id}`, `POST /api/backups/{id}/restore` — конфигурационные копии. Содержат только устройства, правила и справочники объектов; не содержат учётные записи, сессии, доступы Ujin, обращения и файлы жителей.
- `GET /api/profile`; `PUT /api/profile {display_name?,notification_preferences?}`. Настройки `incidents,tickets,news,scenarios,marketing` принимают только boolean. Через профиль нельзя поменять роль, логин или квартиру.
- `/api/integration/*`, `/api/export`, `/api/import`, `/api/emulation`, `/api/demo/*` — администратор.

Резервная копия конфигурации не является полной копией SQLite. Перед восстановлением проверяется целостность связей и сохранность назначений жителей. Старые отложенные действия отменяются; очереди Ujin согласуются с новой конфигурацией.
