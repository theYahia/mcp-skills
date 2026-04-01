---
id: stock-check-reserve
name: "Проверка остатков и резервов"
version: 1.0.0
category: ecommerce
persona: [ecommerce-owner, warehouse-manager]
servers: [@theyahia/moysklad-mcp]
env_required: [MOYSKLAD_TOKEN]
tags: [stock, inventory, warehouse, alert]
complexity: single-server
time_saving: "15мин → 20сек"
premium: false
---

# Проверка остатков и резервов

> Проверка текущих остатков по всем складам, выявление товаров с критически низким запасом и отчёт по резервам.

## When to use

- Ежедневная утренняя проверка остатков перед началом продаж
- Перед запуском рекламной кампании — убедиться, что товар в наличии
- Получение сводки по складам для закупки

## Required servers

| Server | npm package | Tools used |
|--------|-------------|------------|
| МойСклад | `@theyahia/moysklad-mcp` | `search_products`, `get_stock`, `get_stock_by_store`, `list_stores` |

## Workflow

### Step 1: Получить список складов

```
Use tool: list_stores (moysklad-mcp)
Parameters: {}
```

Получаем названия и UUID всех складов для контекста.

### Step 2: Получить сводный отчёт по остаткам

```
Use tool: get_stock (moysklad-mcp)
Parameters: {}
```

Возвращает: `quantity` (всего), `reserve` (в резерве), `inTransit` (в пути), `stock` (свободный остаток) для каждого товара.

### Step 3: Детализация по складам (если нужно)

```
Use tool: get_stock_by_store (moysklad-mcp)
Parameters: {}
```

Разбивка остатков по каждому складу. Полезно для перемещений.

### Step 4: Поиск конкретного товара (опционально)

```
Use tool: search_products (moysklad-mcp)
Parameters: { "query": "Название или артикул" }
```

Точечная проверка по имени или артикулу.

## Error handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `get_stock` returns empty | Нет товаров в системе | Проверить, что товары заведены в МойСклад |
| 401 Unauthorized | Невалидный MOYSKLAD_TOKEN | Перегенерировать токен в настройках МойСклад |
| Timeout | Слишком много товаров | Использовать `search_products` для точечных запросов |

## Example prompt

```
Покажи текущие остатки. Выдели товары, где свободный остаток < 5 штук.
Сколько всего в резерве?
```

## Expected result

```
Сводка по остаткам (3 склада, 147 SKU):

КРИТИЧЕСКИ НИЗКИЙ ЗАПАС (< 5 шт):
| Товар               | Свободно | Резерв | В пути |
|---------------------|----------|--------|--------|
| iPhone 15 Pro 256GB | 2        | 3      | 0      |
| AirPods Pro 2       | 1        | 0      | 10     |
| Samsung S24 Ultra   | 4        | 2      | 0      |

Общий резерв: 89 единиц на сумму 2 340 000 ₽
Товаров в пути: 45 единиц

Рекомендация: Заказать iPhone 15 Pro и Samsung S24 Ultra.
AirPods Pro — 10 шт в пути, ожидайте поставку.
```
