---
id: bulk-shipments
name: "Массовое создание заказов на доставку"
version: 1.0.0
category: ecommerce
persona: [ecommerce-owner, ops-manager, warehouse-manager]
servers: [@theyahia/cdek-mcp]
env_required: [CDEK_CLIENT_ID, CDEK_CLIENT_SECRET]
tags: [shipping, bulk, cdek, automation]
complexity: single-server
time_saving: "2ч → 5мин"
premium: false
---

# Массовое создание заказов на доставку

> Пакетное создание заказов в СДЭК из списка. Один запрос на каждый заказ с автоматическим формированием трек-номеров и штрихкодов.

## When to use

- Накопилось 10+ оплаченных заказов, нужно отправить разом
- Ежедневная отгрузка со склада
- Миграция заказов из другой системы в СДЭК

## Required servers

| Server | npm package | Tools used |
|--------|-------------|------------|
| СДЭК | `@theyahia/cdek-mcp` | `create_order`, `get_order`, `generate_barcode`, `create_courier_pickup` |

## Workflow

### Step 1: Подготовить список заказов

Входные данные — массив заказов с адресами и получателями:

```json
[
  { "name": "Иванов И.", "phone": "+79001111111", "postal_code": "630001", "address": "ул. Ленина 1", "weight": 1500, "order_number": "ORD-001" },
  { "name": "Петров П.", "phone": "+79002222222", "postal_code": "344000", "address": "пр. Буденновский 10", "weight": 800, "order_number": "ORD-002" },
  { "name": "Сидоров С.", "phone": "+79003333333", "postal_code": "190000", "address": "Невский пр. 28", "weight": 2200, "order_number": "ORD-003" }
]
```

### Step 2: Создать каждый заказ в СДЭК

Для каждого элемента списка:

```
Use tool: create_order (cdek-mcp)
Parameters: {
  "tariff_code": 139,
  "from_location": { "code": 44 },
  "to_location": { "postal_code": "<postal_code>", "address": "<address>" },
  "recipient": {
    "name": "<name>",
    "phones": [{ "number": "<phone>" }]
  },
  "packages": [{
    "number": "<order_number>",
    "weight": <weight>,
    "length": 30,
    "width": 20,
    "height": 15
  }]
}
```

Сохранить возвращённый `uuid` каждого заказа.

### Step 3: Сгенерировать штрихкоды для печати

Для каждого созданного заказа:

```
Use tool: generate_barcode (cdek-mcp)
Parameters: {
  "order_uuid": "<order-uuid>",
  "format": "A4",
  "count": 2
}
```

### Step 4: Вызвать курьера для забора

```
Use tool: create_courier_pickup (cdek-mcp)
Parameters: {
  "order_uuid": "<any-order-uuid>",
  "date": "2026-04-02",
  "time_from": "10:00",
  "time_to": "18:00",
  "sender_name": "ООО Мой Магазин",
  "sender_phone": "+79009999999",
  "address": {
    "code": 44,
    "address": "ул. Складская 5, офис 3"
  },
  "package_count": 3
}
```

### Step 5: Проверить статус заказов

```
Use tool: get_order (cdek-mcp)
Parameters: { "uuid": "<order-uuid>" }
```

Убедиться, что все заказы в статусе `CREATED`.

## Error handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `create_order` 400 | Невалидный адрес/тариф | Логировать ошибку, продолжить с остальными |
| `create_order` 409 | Дублирующий номер заказа | Изменить номер или пропустить |
| `generate_barcode` fails | Заказ ещё не обработан СДЭК | Подождать 30 сек, повторить |
| `create_courier_pickup` fails | Курьер недоступен на дату | Попробовать следующий рабочий день |

## Example prompt

```
Создай заказы СДЭК на доставку до двери для этих получателей:
1. Иванов, +79001111111, Новосибирск 630001, ул. Ленина 1, 1.5 кг
2. Петров, +79002222222, Ростов-на-Дону 344000, пр. Буденновский 10, 0.8 кг
3. Сидоров, +79003333333, СПб 190000, Невский 28, 2.2 кг
Отправка из Москвы. Сгенерируй штрихкоды и вызови курьера на завтра.
```

## Expected result

```
Создано 3 заказа СДЭК:

| # | Получатель | Город         | Трек       | Статус  |
|---|-----------|---------------|------------|---------|
| 1 | Иванов И. | Новосибирск   | 1400123456 | CREATED |
| 2 | Петров П. | Ростов-на-Дону| 1400123457 | CREATED |
| 3 | Сидоров С.| Санкт-Петербург| 1400123458 | CREATED |

Штрихкоды: сгенерированы (A4, по 2 шт)
Курьер: вызван на 02.04.2026, 10:00-18:00, забор 3 посылок
```
