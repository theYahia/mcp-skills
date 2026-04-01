---
id: crm-email-blast
name: "Рассылка по сегменту CRM"
version: 1.0.0
category: comms
persona: [менеджер по продажам, маркетолог]
servers: ["@theyahia/amocrm-mcp", "@theyahia/unisender-mcp"]
env_required: [AMOCRM_SUBDOMAIN, AMOCRM_ACCESS_TOKEN, UNISENDER_API_KEY]
tags: [рассылка, email, amocrm, unisender, сегмент, CRM]
complexity: multi-server
time_saving: "1.5 часа → 5 минут"
premium: false
---

# Рассылка по сегменту CRM

## Что делает
Выгружает контакты из amoCRM по фильтрам (стадия сделки, ответственный, тег), формирует сегмент и отправляет email-рассылку через UniSender.

## Требуемые серверы
- `npx -y @theyahia/amocrm-mcp` — лиды, контакты, компании, пайплайны
- `npx -y @theyahia/unisender-mcp` — списки, создание и отправка email

## Переменные окружения
| Переменная | Сервер | Где получить |
|---|---|---|
| `AMOCRM_SUBDOMAIN` | amocrm-mcp | Ваш поддомен (company.amocrm.ru) |
| `AMOCRM_ACCESS_TOKEN` | amocrm-mcp | amoCRM → Настройки → Интеграции → OAuth |
| `UNISENDER_API_KEY` | unisender-mcp | UniSender → Настройки → API-ключ |

## Шаги
1. Вызвать `list_pipelines` (amocrm) — получить воронки и стадии для фильтрации
2. Вызвать `list_leads` (amocrm) с фильтром по стадии/воронке — получить целевые сделки
3. Для каждой сделки вызвать `get_lead` (amocrm) с контактами — собрать email-адреса
4. Вызвать `list_contacts` (amocrm) — дополнительная фильтрация если нужно
5. Вызвать `get_lists` (unisender) — найти или создать список рассылки
6. Вызвать `create_email` (unisender) — создать письмо
7. Вызвать `send_email` (unisender) — отправить рассылку
8. Вызвать `add_note` (amocrm) — зафиксировать в сделках факт отправки письма

## Пример использования
«Отправь письмо "Специальное предложение до конца месяца" всем лидам на стадии "Переговоры" в воронке "Основная"»

## Обработка ошибок
- Если у лидов нет email → исключить, сообщить количество лидов без email
- Если сегмент слишком большой (>5000) → предупредить о лимитах UniSender, предложить разбить
- Если amoCRM вернул ошибку авторизации → проверить токен, предложить обновить

## Ожидаемый результат
Отчёт о рассылке: количество лидов в сегменте, количество валидных email, количество отправленных писем, список лидов без email. Факт отправки зафиксирован в заметках amoCRM.
