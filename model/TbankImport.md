Модели импорта траназакций
---

**TbankImport** (информация о факте импорта) и **TbankTransaction** (сами транзакции с ссылкой на импорт). Вот
корректная структура:

---

## 1. Модель **TbankImport** (информация о сессии импорта)

Хранит метаинформацию о сессии импорта данных из Т-Банка.

| Поле в БД (camelCase) | Поле в JSON (snake_case) | Тип           | Описание                               | Пример значения        |
|-----------------------|--------------------------|---------------|----------------------------------------|------------------------|
| id                    | id                       | Long          | Уникальный ID импорта                  | 1                      |
| filename              | filename                 | String        | Имя исходного файла                    | "tbank_20250406.csv"   |
| createdAt             | created_at               | LocalDateTime | Дата создания записи                   | "2025-04-07T10:00:00Z" |
| updatedAt             | updated_at               | LocalDateTime | Дата обновления                        | "2025-04-07T10:05:00Z" |
| transactionsCount     | transactions_count       | Integer       | Количество транзакций                  | 42                     |
| status                | status                   | String        | Статус импорта (SUCCESS/ERROR/STARTED) | "SUCCESS"              |

**Пример записи:**

```json
{
    "id": 1,
    "filename": "tbank_20250406.csv",
    "created_at": "2025-04-07T10:00:00Z",
    "updated_at": "2025-04-07T10:05:00Z",
    "transactions_count": 42,
    "status": "SUCCESS"
}
```

---

## 2. Модель **TbankTransaction** (данные транзакций)

Содержит сырые данные транзакций с привязкой к сессии импорта.

| Поле в БД (camelCase)  | Поле в JSON (snake_case) | Тип           | Описание                        | Пример значения       |
|------------------------|--------------------------|---------------|---------------------------------|-----------------------|
| id                     | id                       | Long          | Уникальный идентификатор записи | 1                     |
| operationDate          | operation_date           | LocalDateTime | Дата и время операции           | "06.04.2025 18:33:21" |
| paymentDate            | payment_date             | LocalDate     | Дата платежа                    | "06.04.2025"          |
| cardNumber             | card_number              | String        | Номер карты (маскированный)     | "*3829"               |
| status                 | status                   | String        | Статус операции                 | "OK"                  |
| operationAmount        | operation_amount         | Decimal       | Сумма операции                  | -107.00               |
| operationCurrency      | operation_currency       | String        | Валюта операции                 | "RUB"                 |
| paymentAmount          | payment_amount           | Decimal       | Сумма платежа                   | -107.00               |
| paymentCurrency        | payment_currency         | String        | Валюта платежа                  | "RUB"                 |
| cashback               | cashback                 | Decimal       | Размер кэшбэка                  | 23.00                 |
| category               | category                 | String        | Категория операции              | "Аптеки"              |
| mcc                    | mcc                      | Integer       | Код MCC торговой точки          | 5912                  |
| description            | description              | String        | Описание операции               | "Аптека «Апрель»"     |
| bonuses                | bonuses                  | Decimal       | Бонусы (включая кэшбэк)         | 1.00                  |
| investmentRounding     | investment_rounding      | Decimal       | Округление на инвесткопилку     | 0.00                  |
| roundedOperationAmount | rounded_operation_amount | Decimal       | Сумма с округлением             | 107.00                |
| rowHash                | row_hash                 | String        | SHA-256 хеш всех полей*         | "a1b2c3..."           |
| importId               | import_id                | Long          | Идентификатор импортп           | 1                     |

*Хеш вычисляется по всем полям транзакции (кроме id, importId и rowHash)

**Пример записи:**

```json
{
    "id": 1,
    "operation_date": "06.04.2025 18:33:21",
    "payment_date": "06.04.2025",
    "card_number": "*3829",
    "status": "OK",
    "operation_amount": -107.00,
    "operation_currency": "RUB",
    "payment_amount": -107.00,
    "payment_currency": "RUB",
    "cashback": null,
    "category": "Аптеки",
    "mcc": 5912,
    "description": "Аптека «Апрель»",
    "bonuses": 1.00,
    "investment_rounding": 0.00,
    "rounded_operation_amount": 107.00,
    "row_hash": "a1b2c3d4e5f67890123456789abcdef01234567",
    "import_id": 1
}
```

---

### Связь между моделями

![](https://www.mermaidchart.com/raw/f6a49920-c65f-4208-a9b7-7cfb1ab296b1?theme=light&version=v0.1&format=svg)

```mermaid
erDiagram
    TBANK_IMPORT ||--o{ TBANK_TRANSACTION : "1 ко многим"
    TBANK_IMPORT {
        uuid id PK
        string filename
        datetime createdAt
        datetime updatedAt
        integer transactionsCount
        string status
    }
    TBANK_TRANSACTION {
        uuid id PK
        uuid importId FK
        datetime operationDate
        date paymentDate
        string cardNumber
        decimal operationAmount
        string rowHash
        ...other_fields...
    }
```

**Ключевые особенности:**

1. При импорте сначала создается запись в `TbankImport`
2. Каждая транзакция содержит `import_id` для связи
3. Хеш (`rowHash`) помогает обнаруживать дубликаты/изменения
4. Статус импорта позволяет отслеживать неудачные операции

## Диаграмма последовательности для импорта

![](https://www.mermaidchart.com/raw/fb9d50a7-0b51-4130-ba3b-35330a73fb43?theme=light&version=v0.1&format=svg)

```marmaid
sequenceDiagram
    actor User as Пользователь
    participant App as Приложение
    participant DB as База данных
    participant File as CSV-файл

    User->>App: Загружает CSV файл
    App->>File: Читает файл
    File-->>App: Возвращает данные
    App->>App: Подсчёт строк в файле

    App->>DB: Создать TbankImport (status=STARTED)
    DB-->>App: Возвращает ID импорта

    loop Для каждой строки CSV
        App->>App: Парсинг строки
        App->>App: Вычисление rowHash
        App->>DB: Создать TbankTransaction (importId, rowHash)
        DB-->>App: Подтверждение создания
    end

    App->>DB: Обновить TbankImport (status=SUCCESS, transactionsCount)
    DB-->>App: Подтверждение обновления
    App-->>User: Уведомление об успешном импорте
```