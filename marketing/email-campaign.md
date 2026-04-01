---
id: email-campaign
name: "Email-рассылка по сегменту"
version: 1.0.0
category: marketing
persona: [email-маркетолог, маркетолог]
servers: ["@theyahia/unisender-mcp", "@theyahia/retailcrm-mcp"]
env_required: [UNISENDER_API_KEY, RETAILCRM_DOMAIN, RETAILCRM_API_KEY]
tags: [email, рассылка, сегментация, unisender, retailcrm]
complexity: multi-server
time_saving: "2 часа → 5 минут"
premium: false
---

# Email-рассылка по сегменту

## Что делает
Выгружает сегмент клиентов из RetailCRM, создаёт и отправляет email-рассылку через UniSender. Полный цикл от сегментации до отправки.

## Требуемые серверы
- `npx -y @theyahia/unisender-mcp` — списки, создание писем, отправка
- `npx -y @theyahia/retailcrm-mcp` — клиенты, заказы, сегментация

## Переменные окружения
| Переменная | Сервер | Где получить |
|---|---|---|
| `UNISENDER_API_KEY` | unisender-mcp | UniSender → Настройки → API |
| `RETAILCRM_DOMAIN` | retailcrm-mcp | Домен вашего RetailCRM (yourstore.retailcrm.ru) |
| `RETAILCRM_API_KEY` | retailcrm-mcp | RetailCRM → Настройки → Интеграция → API-ключи |

## Шаги
1. Вызвать `list_customers` (retailcrm) с фильтрами по сегменту (город, дата последнего заказа, сумма)
2. Собрать email-адреса из результата
3. Вызвать `get_lists` (unisender) — найти или создать нужный список рассылки
4. Вызвать `create_email` (unisender) — создать письмо с заданной темой и контентом
5. Вызвать `send_email` (unisender) — отправить рассылку по списку
6. Подтвердить отправку и вывести количество получателей

## Пример использования
«Отправь email с темой "Скидка 20% на повторный заказ" всем клиентам из Москвы, кто не заказывал больше 30 дней»

## Обработка ошибок
- Если сегмент пустой (0 клиентов) → сообщить и предложить расширить фильтры
- Если в UniSender нет нужного списка → создать новый автоматически
- Если email не прошёл валидацию → исключить из рассылки, сообщить количество исключённых

## Ожидаемый результат
Подтверждение отправки: количество получателей, тема письма, список рассылки. Сводка по сегменту: сколько клиентов найдено, сколько email валидных, сколько отправлено.
