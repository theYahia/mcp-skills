---
id: omnichannel-notify
name: "Омниканальное уведомление"
version: 1.0.0
category: comms
persona: [менеджер по продажам, маркетолог, оператор]
servers: ["@theyahia/sms-ru-mcp", "@theyahia/vk-mcp", "@theyahia/mts-exolve-mcp"]
env_required: [SMS_RU_API_ID, VK_ACCESS_TOKEN, MTS_EXOLVE_TOKEN]
tags: [уведомления, омниканальность, sms, vk, viber, mts-exolve]
complexity: multi-server
time_saving: "15 минут → 1 минута"
premium: false
---

# Омниканальное уведомление

## Что делает
Отправляет уведомление клиенту через несколько каналов: SMS (SMS.RU или MTS Exolve), Viber (MTS Exolve), сообщение в VK. Каскадная логика: если один канал недоступен, переключается на следующий.

## Требуемые серверы
- `npx -y @theyahia/sms-ru-mcp` — отправка SMS
- `npx -y @theyahia/vk-mcp` — сообщения в VK
- `npx -y @theyahia/mts-exolve-mcp` — SMS, звонки, Viber

## Переменные окружения
| Переменная | Сервер | Где получить |
|---|---|---|
| `SMS_RU_API_ID` | sms-ru-mcp | sms.ru → API ID |
| `VK_ACCESS_TOKEN` | vk-mcp | vk.com/dev → Токен сообщества |
| `MTS_EXOLVE_TOKEN` | mts-exolve-mcp | exolve.ru → Личный кабинет |

## Шаги
1. Определить доступные каналы получателя (телефон → SMS/Viber, VK ID → VK)
2. Попробовать основной канал: `send_viber_message` (mts-exolve) — Viber как приоритетный (бесплатный для клиента)
3. Если Viber не доставлен → `send_sms` (sms-ru) — SMS как fallback
4. Если есть VK ID → отправить через `get_wall` / API VK (информационный пост в сообщество)
5. Вызвать `check_status` (sms-ru) или `get_sms_status` (mts-exolve) — подтвердить доставку
6. Сформировать отчёт о доставке по каналам

## Пример использования
«Отправь уведомление "Ваш заказ собран и готов к выдаче" на телефон +79001234567 и в VK»

## Обработка ошибок
- Если Viber недоступен → автоматический fallback на SMS
- Если SMS не отправилось (баланс, невалидный номер) → попробовать через второго провайдера (MTS Exolve)
- Если все каналы недоступны → сообщить об ошибке с деталями по каждому каналу

## Ожидаемый результат
Отчёт о доставке: канал отправки, статус (доставлено/не доставлено/ожидает), время отправки. Если использован fallback — указать причину переключения.
