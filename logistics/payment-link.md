---
id: payment-link
name: Создать платёжную ссылку
version: 1.0.0
category: logistics
persona: [seller, support]
servers:
  - @theyahia/yookassa-mcp
env_required:
  - YOOKASSA_SHOP_ID
  - YOOKASSA_SECRET_KEY
tags: [payment, yookassa, link, checkout]
complexity: single-server
time_saving: "5 мин → 10 сек"
premium: false
---

# Создать платёжную ссылку

## Что делает
Создаёт платёжную ссылку через ЮKassa с указанной суммой, описанием и способом оплаты. Возвращает URL, по которому клиент может оплатить. Поддерживает банковские карты, СБП, ЮMoney, Сбербанк Онлайн, рассрочку.

## Требуемые серверы
- `npx -y @theyahia/yookassa-mcp` — создание платежей, управление оплатами

## Переменные окружения
| Переменная | Сервер | Где получить |
|-----------|--------|-------------|
| YOOKASSA_SHOP_ID | yookassa-mcp | https://yookassa.ru/my/shop-settings |
| YOOKASSA_SECRET_KEY | yookassa-mcp | https://yookassa.ru/my/merchant/integration/api-keys |

## Шаги

1. **Создать платёж** — вызвать `create_payment` из yookassa-mcp:
   - `amount` — сумма в рублях (например, 1500)
   - `currency` — «RUB» (по умолчанию)
   - `description` — описание платежа (например, «Оплата заказа #1234»)
   - `capture` — true (одностадийный, деньги сразу списываются)
   - `return_url` — URL для возврата клиента после оплаты (опционально)
   - `payment_method_type` — способ оплаты: bank_card, sbp, yoo_money, sberbank и др. (опционально, если не указан — клиент выбирает сам)
   - `metadata` — произвольные данные (order_id, client_id и др.)

2. **Извлечь URL** — из ответа create_payment получить поле `confirmation.confirmation_url`

3. **Отдать ссылку пользователю** — вернуть:
   - URL для оплаты
   - ID платежа (для последующей проверки статуса)
   - Статус (pending)

4. **(Опционально) Проверить статус** — вызвать `get_payment` из yookassa-mcp:
   - Передать payment_id
   - Получить текущий статус: pending → waiting_for_capture → succeeded

## Пример использования
«Создай ссылку на оплату 5000 рублей за консультацию»

«Сделай платёжную ссылку на 12500₽ для заказа #7890, оплата по СБП»

«Выставь счёт клиенту на 3200 рублей через ЮKassa»

## Обработка ошибок
- Если YOOKASSA_SHOP_ID не задан → инструкция: «Получите Shop ID в личном кабинете ЮKassa → Настройки магазина»
- Если сумма < 1₽ → сообщить о минимальной сумме платежа
- Если payment_method_type не поддерживается магазином → предложить другой способ оплаты
- Если API вернул ошибку 401 → проверить YOOKASSA_SECRET_KEY

## Ожидаемый результат
Пользователь получает готовую ссылку на оплату, которую можно отправить клиенту в мессенджер, email или вставить на сайт. Также получает payment_id для отслеживания статуса оплаты.
