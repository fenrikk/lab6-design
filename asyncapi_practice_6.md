# ПР-6. AsyncAPI та Подійно-орієнтована архітектура

**Студент:** Стукалов Нікіта  

---

## 1. Назва системи

**MedBook** — система онлайн-запису до лікаря

*Примітка: система введена у ПР-5. У цій роботі розглядається її асинхронний інтеграційний шар.*

---

## 2. Опис предметної області

MedBook — це медична інформаційна система, що забезпечує онлайн-запис пацієнтів до лікарів. Ядром системи є мікросервісна архітектура: `AppointmentService` (управління записами), `NotificationService` (надсилання email/SMS), `ReminderService` (нагадування перед прийомом), `AnalyticsService` (збір статистики та бізнес-звітів) та `AuditService` (журнал дій для GDPR-відповідності).

**Проблема:** ці сервіси мають потребу реагувати на одні й ті самі події (запис створено, скасовано, відвідано), але не повинні знати один про одного і не можуть чекати на відповідь один від одного — кожен з них є самостійним та незалежно розгорнутим.

---

## 3. Обґрунтування вибору подійно-орієнтованої архітектури

### Чому синхронний REST тут не підходить

При синхронному REST-підході `AppointmentService` після створення запису мав би послідовно викликати:
1. `POST /notifications/send` → чекати 200 OK
2. `POST /analytics/track` → чекати 200 OK
3. `POST /audit/log` → чекати 200 OK

Це породжує критичні проблеми:
- **Зв'язність:** `AppointmentService` змушений знати адреси і контракти всіх трьох сервісів.
- **Крихкість:** якщо `NotificationService` недоступний — запис до лікаря не завершується.
- **Продуктивність:** відповідь клієнту затримується на суму всіх downstream-запитів.
- **Масштабованість:** додавання нового споживача (наприклад, `RecommendationService`) потребує зміни коду `AppointmentService`.

### Чому EDA вирішує ці проблеми

При подійно-орієнтованій архітектурі `AppointmentService` лише **публікує подію** `appointment.created` до брокера — і більше нічого не знає про споживачів. Кожен сервіс підписується незалежно і реагує у власному темпі. Нові споживачі додаються **без зміни коду видавця**. Брокер гарантує доставку навіть при тимчасовій недоступності підписника.

---

## 4. Перелік подій

### Подія 1: `appointment.created`

| Атрибут | Значення |
|---|---|
| **Назва** | `appointment.created` |
| **Ініціатор (видавець)** | `AppointmentService` |
| **Підписники** | `NotificationService`, `ReminderService`, `AnalyticsService`, `AuditService` |
| **Бізнес-сенс** | Пацієнт успішно записався до лікаря; усі зацікавлені сторони мають отримати сигнал |
| **Момент виникнення** | Одразу після успішного збереження запису в БД `AppointmentService` |

**Реакція підписників:**
- `NotificationService` → надсилає email-підтвердження пацієнту
- `ReminderService` → планує нагадування за 24 год та за 1 год до прийому
- `AnalyticsService` → фіксує подію у статистику завантаженості лікарів
- `AuditService` → записує факт дії у журнал для GDPR

---

### Подія 2: `appointment.cancelled`

| Атрибут | Значення |
|---|---|
| **Назва** | `appointment.cancelled` |
| **Ініціатор (видавець)** | `AppointmentService` |
| **Підписники** | `NotificationService`, `ReminderService`, `AnalyticsService`, `AuditService` |
| **Бізнес-сенс** | Запис скасовано (пацієнтом або адміністратором); слот звільнено |
| **Момент виникнення** | Після зміни статусу запису на `cancelled` |

**Реакція підписників:**
- `NotificationService` → надсилає SMS/email про скасування
- `ReminderService` → скасовує всі заплановані нагадування для цього запису
- `AnalyticsService` → оновлює показник відтоку записів
- `AuditService` → фіксує хто і коли скасував

---

### Подія 3: `appointment.reminder`

| Атрибут | Значення |
|---|---|
| **Назва** | `appointment.reminder` |
| **Ініціатор (видавець)** | `ReminderService` (cron-планувальник) |
| **Підписники** | `NotificationService` |
| **Бізнес-сенс** | Настав час нагадати пацієнту про майбутній прийом |
| **Момент виникнення** | За 24 години та за 1 годину до початку прийому |

---

### Подія 4: `notification.delivered`

| Атрибут | Значення |
|---|---|
| **Назва** | `notification.delivered` |
| **Ініціатор (видавець)** | `NotificationService` |
| **Підписники** | `AuditService`, `AppointmentService` |
| **Бізнес-сенс** | Підтвердження того, що нотифікація реально дійшла до пацієнта |
| **Момент виникнення** | Після отримання підтвердження від поштового/SMS-провайдера |

---

## 5. Схема взаємодії

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                         ВИДАВЦІ (Publishers)                                ║
║                                                                              ║
║  ┌─────────────────────┐        ┌─────────────────────┐                     ║
║  │   AppointmentService│        │   ReminderService   │                     ║
║  │  (REST API + Worker)│        │  (Cron Scheduler)   │                     ║
║  └──────────┬──────────┘        └──────────┬──────────┘                     ║
║             │                              │                                 ║
║  publishes  │ appointment.created          │ appointment.reminder            ║
║             │ appointment.cancelled        │                                 ║
╚═════════════╪══════════════════════════════╪════════════════════════════════╝
              │                              │
              ▼                              ▼
╔═════════════════════════════════════════════════════════════════════════════╗
║                    БРОКЕР ПОВІДОМЛЕНЬ — Apache Kafka                        ║
║                                                                             ║
║  ┌─────────────────────────────────────────────────────────────────────┐   ║
║  │  Topic: medbook.appointments.created   (partitions: 3, repl: 2)    │   ║
║  ├─────────────────────────────────────────────────────────────────────┤   ║
║  │  Topic: medbook.appointments.cancelled (partitions: 3, repl: 2)    │   ║
║  ├─────────────────────────────────────────────────────────────────────┤   ║
║  │  Topic: medbook.appointments.reminder  (partitions: 1, repl: 2)    │   ║
║  ├─────────────────────────────────────────────────────────────────────┤   ║
║  │  Topic: medbook.notifications.delivered (partitions: 1, repl: 2)   │   ║
║  └─────────────────────────────────────────────────────────────────────┘   ║
╚══════════════════╤═════════════════╤═════════════════╤═══════════════════╤═╝
                   │                 │                  │                   │
   ┌───────────────┘   ┌─────────────┘   ┌─────────────┘   ┌──────────────┘
   ▼                   ▼                  ▼                  ▼
╔══════════════════════════════════════════════════════════════════════════════╗
║                         ПІДПИСНИКИ (Subscribers)                            ║
║                                                                              ║
║  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐            ║
║  │ NotificationSvc  │  │  AnalyticsSvc    │  │   AuditSvc     │            ║
║  │ subscribes:      │  │  subscribes:     │  │  subscribes:   │            ║
║  │ • appt.created   │  │  • appt.created  │  │  • appt.created│            ║
║  │ • appt.cancelled │  │  • appt.cancelled│  │  • appt.cancel.│            ║
║  │ • appt.reminder  │  │                  │  │  • notif.deliv.│            ║
║  │                  │  └──────────────────┘  └────────────────┘            ║
║  │ publishes:       │                                                        ║
║  │ • notif.delivered│                                                        ║
║  └──────────────────┘                                                        ║
╚══════════════════════════════════════════════════════════════════════════════╝

Напрям руху повідомлень:
  Publisher ──► Kafka Topic ──► Consumer Group (Subscriber)
  [push]                        [pull / poll]
```

---

## 6. Фрагмент специфікації AsyncAPI

Повна специфікація знаходиться у файлі **`asyncapi.yaml`**. Нижче — ключові фрагменти з поясненнями.

### Заголовок і сервери

```yaml
asyncapi: 2.6.0
info:
  title: MedBook Event-Driven Integration API
  version: 1.0.0

servers:
  production:
    url: kafka.medbook.internal:9092
    protocol: kafka
```

### Канали та операції

```yaml
channels:
  medbook/appointments/created:
    publish:                          # AppointmentService публікує
      operationId: publishAppointmentCreated
      message:
        $ref: '#/components/messages/AppointmentCreatedMessage'

  medbook/appointments/cancelled:
    publish:
      operationId: publishAppointmentCancelled
      message:
        $ref: '#/components/messages/AppointmentCancelledMessage'

  medbook/appointments/reminder:
    subscribe:                        # NotificationService підписується
      operationId: receiveAppointmentReminder
      message:
        $ref: '#/components/messages/AppointmentReminderMessage'
```

*Повна специфікація з усіма каналами, payload-схемами та прикладами — у `asyncapi.yaml`.*

---

## 7. Пояснення структури повідомлення `AppointmentCreatedMessage`

### Загальна структура

```
AppointmentCreatedMessage
├── headers (envelope)
│   ├── messageId       — унікальний ID для дедуплікації
│   ├── correlationId   — ID запиту, що породив подію (для трасування)
│   ├── timestamp       — час публікації (мілісекунди UNIX epoch)
│   └── version         — версія схеми payload (для сумісності при еволюції)
└── payload (business data)
    ├── appointmentId   — UUID запису [REQUIRED]
    ├── patientId       — UUID пацієнта [REQUIRED]
    ├── doctorId        — UUID лікаря [REQUIRED]
    ├── startTime       — початок прийому ISO 8601 [REQUIRED]
    ├── endTime         — кінець прийому ISO 8601 [REQUIRED]
    ├── specialization  — спеціалізація лікаря [REQUIRED]
    └── notes           — примітки пацієнта [OPTIONAL]
```

### Детальний опис полів payload

| Поле | Тип | Обов'язкове | Опис |
|---|---|---|---|
| `appointmentId` | `string (uuid)` | **так** | Первинний ідентифікатор запису. Використовується підписниками для ідемпотентності |
| `patientId` | `string (uuid)` | **так** | Ідентифікатор пацієнта; `NotificationService` за ним отримує email/phone |
| `doctorId` | `string (uuid)` | **так** | Ідентифікатор лікаря; `AnalyticsService` групує статистику за лікарем |
| `startTime` | `string (datetime)` | **так** | ISO 8601 з timezone; `ReminderService` обчислює дельту до нагадування |
| `endTime` | `string (datetime)` | **так** | Кінець прийому; потрібен для відображення в UI та розрахунку тривалості |
| `specialization` | `string` | **так** | Спеціалізація лікаря; `AnalyticsService` формує звіти по профілю |
| `notes` | `string` | ні | Нотатки пацієнта; передаються у нотифікацію лікаря |

### Можливі помилки через некоректне повідомлення

| Помилка | Наслідок |
|---|---|
| Відсутній `appointmentId` | `NotificationService` не може сформувати унікальне посилання на запис у листі |
| `startTime` без timezone | `ReminderService` помилково обчислить час нагадування (off-by-1-hour при DST) |
| Невалідний UUID у `patientId` | `NotificationService` не знайде пацієнта у своїй БД → silent failure; нотифікація не надіслана |
| Відсутній `doctorId` | `AnalyticsService` не може агрегувати статистику; рядок потрапляє до "unknown doctor" |
| Зайві поля (PHI/PII) у payload | Порушення GDPR: медичні дані зберігаються у Kafka topic довше, ніж дозволено |

---

## 8. Порівняння OpenAPI та AsyncAPI

| Критерій | OpenAPI (REST) | AsyncAPI (EDA) |
|---|---|---|
| **Стиль взаємодії** | Синхронний: клієнт надсилає запит і чекає на відповідь | Асинхронний: видавець публікує подію і не чекає реакції |
| **Основна одиниця опису** | `path` (endpoint) + HTTP-метод | `channel` (topic/queue) + операція `publish`/`subscribe` |
| **Роль посередника** | Відсутній: клієнт звертається напряму до сервера | Брокер повідомлень (Kafka, RabbitMQ) — обов'язковий учасник |
| **Спосіб обміну даними** | Request/Response: один запит — одна відповідь | Event/Message: одна подія може мати багато підписників |
| **Ініціатор взаємодії** | Клієнт (pull-модель) | Видавець (push-модель до брокера) |
| **Гарантії доставки** | HTTP-рівень: retry на стороні клієнта | Брокер: at-least-once, at-most-once або exactly-once |
| **Зв'язність компонентів** | Тісна: клієнт знає адресу сервера | Слабка: видавець і підписник не знають один про одного |
| **Версіонування** | URL (`/v1/`, `/v2/`) або заголовок | Schema Registry або `version` у заголовку повідомлення |
| **Інструменти** | Swagger UI, Postman, Mock Server | AsyncAPI Studio, Microcks, Kafka UI |
| **Типові сценарії** | CRUD-операції, запити даних, REST API для клієнтів | Нотифікації, аудит, аналітика, saga-оркестрація, streaming |

---

## 9. Валідація і контроль якості специфікації

### Два рівні перевірки

```
Специфікація asyncapi.yaml
        │
        ├──► Spec Validation (AsyncAPI CLI)
        │    "Чи є цей документ валідним AsyncAPI-документом?"
        │    Перевіряє: синтаксис YAML, обов'язкові поля,
        │    відповідність схемі AsyncAPI 2.6.0,
        │    коректність $ref посилань
        │
        └──► Linting (Spectral)
             "Чи відповідає документ нашим інженерним стандартам?"
             Перевіряє: наявність description у всіх каналах,
             наявність operationId, наявність прикладів payload,
             відповідність naming conventions (camelCase, kebab-case),
             відсутність deprecated полів
```

### Команди перевірки

```bash
# 1. Встановлення AsyncAPI CLI
npm install -g @asyncapi/cli

# 2. Валідація структури документа
asyncapi validate asyncapi.yaml

# Очікуваний результат при успіху:
# File asyncapi.yaml is valid! ✅

# 3. Встановлення Spectral
npm install -g @stoplight/spectral-cli

# 4. Linting за вбудованими правилами AsyncAPI
spectral lint asyncapi.yaml --ruleset @stoplight/spectral-asyncapi

# 5. Парсинг і перевірка $ref через AsyncAPI Parser
asyncapi parse asyncapi.yaml
```

### Що перевіряється окремо

| Задача | Інструмент | Що виявляє |
|---|---|---|
| **Spec Validation** | `asyncapi validate` | Невалідний YAML, відсутні обов'язкові поля (`info`, `channels`), некоректний тип |
| **Linting** | `spectral lint` | Відсутні `description`, `operationId`, `example`; порушення naming |
| **$ref перевірка** | `asyncapi parse` | Broken references на неіснуючі `$ref` |
| **Schema validation** | JSON Schema validators | Некоректні типи в payload (напр. `integer` замість `string` для UUID) |

### Конкретні помилки, виявлені під час валідації `asyncapi.yaml`

*Детальний перелік — у файлі `validation_notes.txt`.*

---

## 10. Висновки

Подійно-орієнтована архітектура у MedBook вирішує принципову проблему зв'язності між незалежними мікросервісами: `AppointmentService` публікує подію і не знає, скільки споживачів на неї реагують — сьогодні їх четверо, завтра може бути шість, і жодного рядка коду у видавці змінювати не потрібно.

AsyncAPI-специфікація виступає **архітектурним контрактом** для асинхронного каналу так само, як OpenAPI — для синхронного REST. Вона документує не тільки структуру повідомлень, але й семантику подій, ролі учасників і гарантії доставки.

Найважливішим при проєктуванні payload виявилося **мінімалістичне правило**: у подію потрапляють тільки ті дані, які справді потрібні підписникам — без надлишкових медичних даних, щоб уникнути зберігання PHI у Kafka topic довше за регуляторний термін.

Валідація через `asyncapi validate` і linting через `spectral lint` є окремими, взаємодоповнюючими кроками: перший гарантує синтаксичну коректність, другий — дотримання інженерних стандартів команди. Разом вони роблять специфікацію придатною для автоматичного code scaffold у MuleSoft Design Center або Microcks.
