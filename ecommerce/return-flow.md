---
id: return-flow
name: "Оформление возврата товара"
version: 1.0.0
category: ecommerce
persona: [ecommerce-owner, ops-manager, support-agent]
servers: [@theyahia/cdek-mcp, @theyahia/moysklad-mcp, @theyahia/yookassa-mcp, @theyahia/sms-ru-mcp]
env_required: [CDEK_CLIENT_ID, CDEK_CLIENT_SECRET, MOYSKLAD_TOKEN, YOOKASSA_SHOP_ID, YOOKASSA_SECRET_KEY, SMSRU_API_ID]
tags: [return, refund, reverse-logistics, support]
complexity: multi-server
time_saving: "40мин → 60сек"
premium: false
---

# Оформление возврата товара

> Полный цикл возврата: оформление обратной доставки через СДЭК, приёмка на склад в МойСклад, возврат денег через ЮKassa и уведомление покупателя.

## When to use

- Клиент запросил возврат товара
- Товар повреждён при доставке — нужно забрать обратно
- Ошибочная отправка — не тот товар

## Required servers

| Server | npm package | Tools used |
|--------|-------------|------------|
| СДЭК | `@theyahia/cdek-mcp` | `create_order`, `track_shipment` |
| МойСклад | `@theyahia/moysklad-mcp` | `create_supply`, `search_products`, `get_customer_order` |
| ЮKassa | `@theyahia/yookassa-mcp` | `create_refund` |
| SMS.RU | `@theyahia/sms-ru-mcp` | `send_sms` |

## Workflow

### Step 1: Найти исходный заказ

```
Use tool: get_customer_order (moysklad-mcp)
Parameters: { "order_id": "<order-uuid>" }
```

Получаем данные заказа: товары, суммы, контрагент.

### Step 2: Оформить обратную доставку СДЭК

Создаём заказ с обратным направлением (от покупателя на склад):

```
Use tool: create_order (cdek-mcp)
Parameters: {
  "tariff_code": 139,
  "from_location": { "postal_code": "630001", "address": "ул. Ленина 1, кв. 5" },
  "to_location": { "code": 44 },
  "recipient": {
    "name": "ООО Мой Магазин",
    "phones": [{ "number": "+79009999999" }]
  },
  "sender": {
    "name": "Иванов Иван",
    "phones": [{ "number": "+79001234567" }]
  },
  "packages": [{
    "number": "RET-1234",
    "weight": 1000,
    "length": 20,
    "width": 15,
    "height": 10
  }]
}
```

### Step 3: Уведомить клиента о возврате

```
Use tool: send_sms (sms-ru-mcp)
Parameters: {
  "to": "79001234567",
  "msg": "Возврат оформлен. Курьер СДЭК заберёт посылку. Трек: 1400123456. Деньги вернём после получения товара."
}
```

### Step 4: Отслеживать доставку возврата

```
Use tool: track_shipment (cdek-mcp)
Parameters: { "cdek_number": "1400123456" }
```

Ждём статус `DELIVERED` (доставлен на склад).

### Step 5: Оприходовать товар обратно в МойСклад

```
Use tool: create_supply (moysklad-mcp)
Parameters: {
  "organization_id": "<org-uuid>",
  "counterparty_id": "<counterparty-uuid>",
  "store_id": "<store-uuid>",
  "positions": [{
    "product_id": "<product-uuid>",
    "quantity": 1,
    "price": 2500.00
  }],
  "description": "Возврат по заказу #1234"
}
```

### Step 6: Вернуть деньги через ЮKassa

```
Use tool: create_refund (yookassa-mcp)
Parameters: {
  "payment_id": "<original-payment-uuid>",
  "amount": "2990.00",
  "currency": "RUB",
  "description": "Возврат по заказу #1234"
}
```

### Step 7: Уведомить клиента о возврате денег

```
Use tool: send_sms (sms-ru-mcp)
Parameters: {
  "to": "79001234567",
  "msg": "Товар получен. Возврат 2 990 ₽ оформлен, деньги поступят в течение 3 рабочих дней."
}
```

## Error handling

| Error | Cause | Recovery |
|-------|-------|----------|
| Заказ не найден | Неверный order_id | Попросить номер заказа, искать через `get_orders` |
| `create_refund` 422 | Сумма возврата > суммы платежа | Проверить сумму, использовать частичный возврат |
| `create_refund` 400 | Платёж не в статусе `succeeded` | Проверить `get_payment`, дождаться завершения |
| СДЭК не доставляет обратно | Населённый пункт без забора | Предложить клиенту сдать в ПВЗ самостоятельно |

## Example prompt

```
Оформи возврат по заказу #1234. Клиент Иванов (+79001234567) в Новосибирске хочет вернуть
кроссовки. Организуй обратную доставку СДЭК, оприходуй на склад и верни деньги.
```

## Expected result

```
Возврат по заказу #1234 оформлен:

1. Исходный заказ: Кроссовки Nike Air Max, 7 490 ₽ + доставка 490 ₽
2. Обратная доставка СДЭК: трек 1400123456 (Новосибирск → Москва)
3. SMS отправлено: клиент уведомлён о заборе курьером
4. [После получения] Приёмка МойСклад: +1 шт на основной склад
5. Возврат ЮKassa: 7 980 ₽ → карта клиента (3 рабочих дня)
6. SMS: клиент уведомлён о возврате денег
```
