---
id: fiscal-receipt
name: Формирование чека 54-ФЗ
version: 1.0.0
category: logistics
persona: [accountant]
servers:
  - @theyahia/yookassa-mcp
  - @theyahia/tkassa-mcp
env_required:
  - YOOKASSA_SHOP_ID
  - YOOKASSA_SECRET_KEY
  - TKASSA_TERMINAL_KEY
  - TKASSA_PASSWORD
tags: [receipt, fiscal, 54-fz, tax, vat, online-kassa]
complexity: multi-server
time_saving: "10 мин → 1 мин на чек"
premium: false
---

# Формирование чека 54-ФЗ

## Что делает
Формирует фискальный чек в соответствии с 54-ФЗ для онлайн-платежей. Принимает данные заказа (товары, количество, цены, НДС, система налогообложения) и создаёт чек через ЮKassa или Т-Кассу. Поддерживает чеки прихода, возврата и коррекции.

## Требуемые серверы
- `npx -y @theyahia/yookassa-mcp` — создание чеков для платежей через ЮKassa
- `npx -y @theyahia/tkassa-mcp` — создание закрывающих чеков для платежей через Т-Кассу

## Переменные окружения
| Переменная | Сервер | Где получить |
|-----------|--------|-------------|
| YOOKASSA_SHOP_ID | yookassa-mcp | https://yookassa.ru/my/shop-settings |
| YOOKASSA_SECRET_KEY | yookassa-mcp | https://yookassa.ru/my/merchant/integration/api-keys |
| TKASSA_TERMINAL_KEY | tkassa-mcp | https://business.tbank.ru/oplata/main → Магазины → Terminal Key |
| TKASSA_PASSWORD | tkassa-mcp | https://business.tbank.ru/oplata/main → Магазины → Password |

## Шаги

1. **Определить платёжную систему** — выяснить через какой эквайер прошёл платёж:
   - Если платёж через ЮKassa → использовать yookassa-mcp
   - Если платёж через Т-Кассу → использовать tkassa-mcp
   - Если неизвестно → проверить оба

2. **Сформировать позиции чека** — подготовить данные о товарах:
   - Название товара/услуги (до 128 символов)
   - Количество
   - Цена за единицу
   - Ставка НДС:
     - ЮKassa: vat_code 1=без НДС, 2=0%, 3=10%, 4=20%, 5=10/110, 6=20/120
     - Т-Касса: Tax: none, vat0, vat10, vat20, vat110, vat120

3. **Создать чек через ЮKassa** — вызвать `create_receipt` из yookassa-mcp:
   - `type` — «payment» (чек прихода) или «refund» (чек возврата)
   - `payment_id` — ID платежа (для type=payment)
   - `refund_id` — ID возврата (для type=refund)
   - `customer_email` — email покупателя
   - `items` — массив позиций с description, quantity, amount, vat_code

4. **ИЛИ создать чек через Т-Кассу** — вызвать `send_closing_receipt` из tkassa-mcp:
   - `payment_id` — ID платежа в Т-Кассе
   - `email` — email покупателя
   - `taxation` — система налогообложения: osn, usn_income, usn_income_outcome, envd, esn, patent
   - `items` — массив позиций с Name, Price, Quantity, Amount, Tax, PaymentMethod, PaymentObject

5. **Проверить статус чека**:
   - Для ЮKassa: вызвать `list_receipts` с фильтром по payment_id
   - Для Т-Кассы: вызвать `get_payment_state` для проверки статуса платежа и чека

6. **Сформировать отчёт** — вернуть:
   - ID чека
   - Статус фискализации
   - Сумма чека
   - Список позиций с НДС
   - URL электронного чека (если доступен)

## Пример использования
«Сформируй чек по платежу pay_abc123: 2 товара, НДС 20%, УСН доходы»

«Создай закрывающий чек для платежа в Т-Кассе, email клиента test@mail.ru»

«Чек на услугу консультации 5000₽ без НДС, ОСН»

## Обработка ошибок
- Если payment_id не найден → проверить в обоих эквайерах, сообщить «Платёж не найден ни в ЮKassa, ни в Т-Кассе»
- Если чек уже был отправлен → сообщить «По данному платежу чек уже сформирован» (проверить через list_receipts)
- Если неправильный vat_code → подсказать допустимые значения для выбранного эквайера
- Если email и телефон не указаны → предупредить что чек не может быть отправлен покупателю (требование 54-ФЗ)

## Ожидаемый результат
Пользователь (бухгалтер) получает подтверждение фискализации чека: номер фискального документа, статус «отправлен в ОФД», сумму с разбивкой по НДС, и подтверждение отправки электронного чека покупателю. Полное соответствие 54-ФЗ.
