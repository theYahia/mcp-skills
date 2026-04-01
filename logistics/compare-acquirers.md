---
id: compare-acquirers
name: Сравнение эквайеров
version: 1.0.0
category: logistics
persona: [cfo, business-owner]
servers:
  - @theyahia/yookassa-mcp
  - @theyahia/robokassa-mcp
  - @theyahia/cloudpayments-mcp
env_required:
  - YOOKASSA_SHOP_ID
  - YOOKASSA_SECRET_KEY
  - ROBOKASSA_MERCHANT_LOGIN
  - ROBOKASSA_PASSWORD1
  - ROBOKASSA_PASSWORD2
  - CLOUDPAYMENTS_PUBLIC_ID
  - CLOUDPAYMENTS_API_SECRET
tags: [payments, comparison, acquirer, fees, optimization]
complexity: multi-server
time_saving: "1 ч исследования → 2 мин"
premium: false
---

# Сравнение эквайеров

## Что делает
Для заданной суммы и количества транзакций рассчитывает комиссии у трёх эквайеров (ЮKassa, Robokassa, CloudPayments), сравнивает тарифы и рекомендует самый выгодный вариант. Учитывает способ оплаты, объём и тип бизнеса.

## Требуемые серверы
- `npx -y @theyahia/yookassa-mcp` — данные о платежах и балансе ЮKassa
- `npx -y @theyahia/robokassa-mcp` — создание и проверка счетов Robokassa
- `npx -y @theyahia/cloudpayments-mcp` — платежи и транзакции CloudPayments

## Переменные окружения
| Переменная | Сервер | Где получить |
|-----------|--------|-------------|
| YOOKASSA_SHOP_ID | yookassa-mcp | https://yookassa.ru/my/shop-settings |
| YOOKASSA_SECRET_KEY | yookassa-mcp | https://yookassa.ru/my/merchant/integration/api-keys |
| ROBOKASSA_MERCHANT_LOGIN | robokassa-mcp | https://partner.robokassa.ru/MerchantSettings |
| ROBOKASSA_PASSWORD1 | robokassa-mcp | https://partner.robokassa.ru/MerchantSettings → Пароль #1 |
| ROBOKASSA_PASSWORD2 | robokassa-mcp | https://partner.robokassa.ru/MerchantSettings → Пароль #2 |
| CLOUDPAYMENTS_PUBLIC_ID | cloudpayments-mcp | https://merchant.cloudpayments.ru → Настройки |
| CLOUDPAYMENTS_API_SECRET | cloudpayments-mcp | https://merchant.cloudpayments.ru → API |

## Шаги

1. **Собрать исходные данные** — определить параметры для сравнения:
   - Средний чек (сумма одной транзакции)
   - Количество транзакций в месяц
   - Способы оплаты: банковские карты, СБП, электронные кошельки
   - Тип бизнеса: ИП / ООО / самозанятый

2. **Проверить текущую статистику ЮKassa** — вызвать `get_balance` из yookassa-mcp:
   - Получить текущий баланс
   - Вызвать `list_payments` для анализа последних транзакций и фактических комиссий

3. **Рассчитать комиссии для каждого эквайера**:
   - **ЮKassa**: стандартная комиссия 3.5% для карт, 2.8% для СБП
     - Вызвать `create_payment` (тестовый, без capture) для проверки доступности метода
   - **Robokassa**: комиссия 3.9% для карт, от 1% для электронных кошельков
     - Вызвать `create_invoice` для проверки формирования ссылки
     - Вызвать `check_invoice` для проверки статуса
   - **CloudPayments**: комиссия 2.7% для карт (интернет-эквайринг)
     - Вызвать `get_transaction` для проверки доступности API

4. **Сформировать сравнительную таблицу**:
   - Для каждого эквайера рассчитать:
     - Комиссия за 1 транзакцию (₽)
     - Комиссия за месяц (₽)
     - Комиссия за год (₽)
   - Добавить качественные параметры:
     - Скорость выплат (T+1, T+2, T+3)
     - Поддерживаемые способы оплаты
     - Наличие рекуррентных платежей
     - Поддержка 54-ФЗ (онлайн-кассы)
     - Лимиты на транзакции

5. **Выдать рекомендацию** — определить оптимальный эквайер:
   - Самый дешёвый по комиссии
   - Лучший по совокупности (комиссия + скорость выплат + функционал)
   - Рекомендация с обоснованием

## Пример использования
«Сравни ЮKassa, Robokassa и CloudPayments для интернет-магазина: средний чек 2500₽, 500 транзакций в месяц»

«Какой эквайер выгоднее для подписочного сервиса с рекуррентными платежами?»

«Покажи сравнение комиссий для суммы 100 000₽ в месяц»

## Обработка ошибок
- Если не настроен один из эквайеров → сравнить только доступные, пометить недоступный
- Если API эквайера не отвечает → использовать публичные тарифы с сайта
- Если тестовый платёж отклонён → пометить «требуется верификация аккаунта»

## Ожидаемый результат
Пользователь получает таблицу сравнения трёх эквайеров с конкретными суммами комиссий для его объёма, рекомендацию лучшего варианта и потенциальную экономию при переходе. Формат: таблица + текстовая рекомендация.
