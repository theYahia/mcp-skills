---
id: courier-compare
name: "Сравнение тарифов курьерских служб"
version: 1.0.0
category: ecommerce
persona: [ecommerce-owner, ops-manager, logistics-manager]
servers: [@theyahia/cdek-mcp, @theyahia/boxberry-mcp, @theyahia/delovye-linii-mcp, @theyahia/pochta-russia-mcp]
env_required: [CDEK_CLIENT_ID, CDEK_CLIENT_SECRET, BOXBERRY_TOKEN, DL_API_KEY, POCHTA_TOKEN, POCHTA_LOGIN, POCHTA_PASSWORD]
tags: [shipping, comparison, delivery, tariff]
complexity: multi-server
time_saving: "30мин → 45сек"
premium: false
---

# Сравнение тарифов курьерских служб

> Параллельный расчёт стоимости и сроков доставки через СДЭК, Boxberry, Деловые Линии и Почту России. Выбор оптимального варианта по цене/скорости.

## When to use

- Клиент спрашивает варианты доставки и стоимость
- Оптимизация логистических расходов — поиск самого дешёвого перевозчика
- Сравнение сроков для срочных заказов

## Required servers

| Server | npm package | Tools used |
|--------|-------------|------------|
| СДЭК | `@theyahia/cdek-mcp` | `calculate_tariff` |
| Boxberry | `@theyahia/boxberry-mcp` | `calc_delivery` |
| Деловые Линии | `@theyahia/delovye-linii-mcp` | `calculate` |
| Почта России | `@theyahia/pochta-russia-mcp` | `calculate` |

## Workflow

### Step 1: Рассчитать тариф СДЭК

```
Use tool: calculate_tariff (cdek-mcp)
Parameters: {
  "from_location": { "postal_code": "101000" },
  "to_location": { "postal_code": "630001" },
  "packages": [{ "weight": 2000, "length": 30, "width": 20, "height": 15 }],
  "tariff_code": 139
}
```

Tariff codes: 137 = до ПВЗ, 139 = до двери, 366 = посылка до ПВЗ.

### Step 2: Рассчитать тариф Boxberry

```
Use tool: calc_delivery (boxberry-mcp)
Parameters: {
  "weight": 2000,
  "target": "630001",
  "ordersum": 5000,
  "deliverysum": 0,
  "paysum": 0
}
```

### Step 3: Рассчитать тариф Деловых Линий

```
Use tool: calculate (delovye-linii-mcp)
Parameters: {
  "derival_city": "Москва",
  "arrival_city": "Новосибирск",
  "cargo_weight": 2.0,
  "cargo_length": 0.3,
  "cargo_width": 0.2,
  "cargo_height": 0.15
}
```

### Step 4: Рассчитать тариф Почты России

```
Use tool: calculate (pochta-russia-mcp)
Parameters: {
  "from_index": "101000",
  "to_index": "630001",
  "weight": 2000,
  "mail_type": "POSTAL_PARCEL",
  "mail_category": "ORDINARY"
}
```

### Step 5: Сформировать сравнительную таблицу

Сравнить по: цена, срок, тип доставки (ПВЗ/дверь), наложенный платёж.

## Error handling

| Error | Cause | Recovery |
|-------|-------|----------|
| СДЭК returns error | Нет доставки в этот населённый пункт | Исключить из сравнения, предложить альтернативу |
| Boxberry timeout | API временно недоступен | Пометить "Н/Д", сравнить остальных |
| Почта России 400 | Неверный индекс | Проверить индекс через DaData `suggest_address` |
| Все перевозчики ошибки | Невалидные параметры | Проверить вес (граммы vs кг) и размеры |

## Example prompt

```
Сравни стоимость доставки посылки 2 кг (30x20x15 см) из Москвы в Новосибирск (630001).
Покажи все варианты: СДЭК, Boxberry, Деловые Линии, Почта России.
```

## Expected result

```
Сравнение доставки: Москва → Новосибирск (2 кг, 30x20x15 см)

| Перевозчик      | До ПВЗ   | До двери | Срок      |
|-----------------|----------|----------|-----------|
| СДЭК            | 390 ₽    | 590 ₽    | 3-5 дней  |
| Boxberry         | 350 ₽    | —        | 5-7 дней  |
| Деловые Линии   | 820 ₽    | 1 100 ₽  | 4-6 дней  |
| Почта России    | 280 ₽    | —        | 7-14 дней |

Рекомендация:
- Дешевле всего: Почта России (280 ₽), но 7-14 дней
- Оптимум цена/скорость: СДЭК до ПВЗ (390 ₽, 3-5 дней)
- До двери: СДЭК (590 ₽)
```
