---
id: order-payment-delivery
name: "Полный цикл e-com заказа"
version: 1.0.0
category: ecommerce
persona: [ecommerce-owner, ops-manager]
servers: [@theyahia/moysklad-mcp, @theyahia/cdek-mcp, @theyahia/yookassa-mcp, @theyahia/sms-ru-mcp]
env_required: [MOYSKLAD_TOKEN, CDEK_CLIENT_ID, CDEK_CLIENT_SECRET, YOOKASSA_SHOP_ID, YOOKASSA_SECRET_KEY, SMSRU_API_ID]
tags: [order, payment, delivery, sms]
complexity: multi-server
time_saving: "45мин → 90сек"
premium: false
---

# Полный цикл e-com заказа

> Создание заказа в МойСклад, приём оплаты через ЮKassa, оформление доставки СДЭК и SMS-уведомление покупателю — в одном потоке.

## When to use

- Клиент оформил заказ на сайте и нужно провести его через все системы
- Ручная обработка заказа из мессенджера или телефонного звонка
- Пакетная обработка заказов из CRM

## Required servers

| Server | npm package | Tools used |
|--------|-------------|------------|
| МойСклад | `@theyahia/moysklad-mcp` | `search_products`, `get_stock`, `create_counterparty`, `create_customer_order` |
| СДЭК | `@theyahia/cdek-mcp` | `calculate_tariff`, `create_order` |
| ЮKassa | `@theyahia/yookassa-mcp` | `create_payment`, `get_payment` |
| SMS.RU | `@theyahia/sms-ru-mcp` | `send_sms` |

## Workflow

### Step 1: Проверить наличие товара в МойСклад

```
Use tool: search_products (moysklad-mcp)
Parameters: { "query": "Название товара" }
```

Получаем UUID товара и текущую цену.

```
Use tool: get_stock (moysklad-mcp)
Parameters: {}
```

Проверяем, что остаток > 0. Если остаток = 0, СТОП — сообщить клиенту.

### Step 2: Создать контрагента (если новый клиент)

```
Use tool: create_counterparty (moysklad-mcp)
Parameters: {
  "name": "Иванов Иван Иванович",
  "companyType": "individual",
  "phone": "+79001234567",
  "email": "ivan@example.com"
}
```

Если контрагент уже есть — использовать `get_counterparties` для поиска.

### Step 3: Рассчитать стоимость доставки СДЭК

```
Use tool: calculate_tariff (cdek-mcp)
Parameters: {
  "from_location": { "code": 44 },
  "to_location": { "postal_code": "630001" },
  "packages": [{ "weight": 1000, "length": 20, "width": 15, "height": 10 }],
  "tariff_code": 139
}
```

Получаем стоимость и срок доставки.

### Step 4: Создать заказ в МойСклад

```
Use tool: create_customer_order (moysklad-mcp)
Parameters: {
  "organization_id": "<org-uuid>",
  "counterparty_id": "<counterparty-uuid>",
  "positions": [
    {
      "product_id": "<product-uuid>",
      "quantity": 1,
      "price": 2500.00
    }
  ],
  "description": "Заказ #1234. Доставка СДЭК до двери."
}
```

### Step 5: Создать платёж в ЮKassa

```
Use tool: create_payment (yookassa-mcp)
Parameters: {
  "amount": "2990.00",
  "currency": "RUB",
  "description": "Заказ #1234 в магазине",
  "confirmation_type": "redirect",
  "return_url": "https://myshop.ru/order/1234/thanks",
  "metadata": { "order_id": "1234" }
}
```

Отправить confirmation_url клиенту.

### Step 6: Дождаться оплаты и проверить статус

```
Use tool: get_payment (yookassa-mcp)
Parameters: { "payment_id": "<payment-uuid>" }
```

Ожидаемый статус: `succeeded`. Если `canceled` — отменить заказ.

### Step 7: Создать заказ на доставку СДЭК

```
Use tool: create_order (cdek-mcp)
Parameters: {
  "tariff_code": 139,
  "from_location": { "code": 44 },
  "to_location": { "postal_code": "630001", "address": "ул. Ленина, 1, кв. 5" },
  "recipient": {
    "name": "Иванов Иван",
    "phones": [{ "number": "+79001234567" }]
  },
  "packages": [{
    "number": "ORDER-1234",
    "weight": 1000,
    "length": 20,
    "width": 15,
    "height": 10
  }]
}
```

### Step 8: Отправить SMS покупателю

```
Use tool: send_sms (sms-ru-mcp)
Parameters: {
  "to": "79001234567",
  "msg": "Заказ #1234 оплачен! Трек СДЭК: 1234567890. Ожидайте 3-5 дней."
}
```

## Error handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `get_stock` returns 0 | Товар закончился | Уведомить клиента, предложить альтернативу |
| `create_payment` fails 401 | Неверные YOOKASSA_SHOP_ID / SECRET | Проверить credentials в env |
| `calculate_tariff` returns error | Невалидный адрес или тариф | Попробовать другой tariff_code (137=ПВЗ, 139=дверь) |
| `get_payment` status=canceled | Клиент не оплатил | Не создавать заказ в СДЭК, пометить заказ как отменённый |
| `send_sms` fails | Невалидный номер или нет баланса | Проверить баланс через `get_balance`, дублировать в email |

## Example prompt

```
Оформи заказ: клиент Иванов Иван (+79001234567), товар "Кроссовки Nike Air Max" 1шт,
доставка СДЭК до двери в Новосибирск, индекс 630001, ул. Ленина 1 кв 5.
Создай платёж и отправь SMS с трек-номером.
```

## Expected result

```
Заказ обработан:
1. Товар найден: Кроссовки Nike Air Max — 7 490 ₽ (остаток: 23 шт)
2. Контрагент создан: Иванов Иван (ID: abc-123)
3. Доставка СДЭК: 490 ₽, 3-5 рабочих дней
4. Заказ МойСклад #1234 создан (итого: 7 980 ₽)
5. Ссылка на оплату: https://yoomoney.ru/checkout/...
6. [После оплаты] Заказ СДЭК создан, трек: 1234567890
7. SMS отправлено на +79001234567
```
