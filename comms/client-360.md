---
id: client-360
name: "Карточка клиента 360"
version: 1.0.0
category: comms
persona: [менеджер по продажам, аккаунт-менеджер]
servers: ["@theyahia/retailcrm-mcp", "@metarebalance/dadata-mcp", "@theyahia/kontur-focus-mcp"]
env_required: [RETAILCRM_DOMAIN, RETAILCRM_API_KEY, DADATA_API_KEY, DADATA_SECRET_KEY, KONTUR_FOCUS_API_KEY]
tags: [клиент, 360, карточка, retailcrm, dadata, kontur]
complexity: multi-server
time_saving: "1 час → 3 минуты"
premium: false
---

# Карточка клиента 360

## Что делает
Собирает полный профиль клиента из RetailCRM (заказы, история), DaData (компания, адрес) и Контур.Фокус (финансы, арбитраж, лицензии) в единую карточку 360 градусов.

## Требуемые серверы
- `npx -y @theyahia/retailcrm-mcp` — клиенты, заказы, аналитика
- `npx -y @metarebalance/dadata-mcp` — обогащение данных компании
- `npx -y @theyahia/kontur-focus-mcp` — финансовая отчётность, арбитраж, банкротство

## Переменные окружения
| Переменная | Сервер | Где получить |
|---|---|---|
| `RETAILCRM_DOMAIN` | retailcrm-mcp | Домен RetailCRM (yourstore.retailcrm.ru) |
| `RETAILCRM_API_KEY` | retailcrm-mcp | RetailCRM → Настройки → Интеграция → API-ключи |
| `DADATA_API_KEY` | dadata-mcp | dadata.ru → Личный кабинет |
| `DADATA_SECRET_KEY` | dadata-mcp | dadata.ru → Личный кабинет |
| `KONTUR_FOCUS_API_KEY` | kontur-focus-mcp | focus.kontur.ru → API-ключ |

## Шаги
1. Вызвать `get_customer` (retailcrm) — базовые данные клиента, контакты
2. Вызвать `list_orders` (retailcrm) с фильтром по клиенту — история заказов
3. Вызвать `get_orders_summary` (retailcrm) — суммарная статистика
4. Если есть ИНН → вызвать `search_company` (kontur-focus) — найти компанию
5. Вызвать `get_company_brief` (kontur-focus) — краткий отчёт с рисками
6. Вызвать `get_financial_statements` (kontur-focus) — финансовое состояние
7. Вызвать `get_arbitration_cases` (kontur-focus) — судебные дела
8. Дополнить из DaData — актуальный адрес, руководитель, реквизиты
9. Сформировать единую карточку 360

## Пример использования
«Собери полную карточку клиента ООО "Ромашка", ИНН 7707083893»

## Обработка ошибок
- Если клиент не найден в RetailCRM → искать по ИНН/названию в DaData и Контур.Фокус
- Если Контур.Фокус недоступен → карточка без финансовой информации
- Если у клиента нет ИНН (физлицо) → пропустить корпоративные проверки

## Ожидаемый результат
Единая карточка клиента: контакты, история заказов (количество, сумма, средний чек, LTV), данные компании (ИНН, ОГРН, адрес, руководитель), финансовое здоровье, судебные риски, рекомендации по работе с клиентом.
