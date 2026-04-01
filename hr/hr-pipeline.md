---
id: hr-pipeline
name: "HR pipeline end-to-end"
version: 1.0.0
category: hr
persona: [HR-директор, рекрутер]
servers: ["@theyahia/huntflow-mcp", "@theyahia/hh-mcp", "@theyahia/amocrm-mcp", "@theyahia/mts-exolve-mcp"]
env_required: [HUNTFLOW_TOKEN, HH_ACCESS_TOKEN, AMOCRM_SUBDOMAIN, AMOCRM_ACCESS_TOKEN, MTS_EXOLVE_TOKEN]
tags: [hr, pipeline, рекрутинг, воронка, huntflow, amocrm]
complexity: multi-server
time_saving: "1 день → 15 минут"
premium: false
---

# HR pipeline end-to-end

## Что делает
Полный цикл найма: поиск кандидатов на hh.ru, ведение в HuntFlow ATS, создание задач в amoCRM для нанимающего менеджера, уведомление кандидатов через MTS Exolve (SMS/звонок).

## Требуемые серверы
- `npx -y @theyahia/huntflow-mcp` — ATS: вакансии и кандидаты
- `npx -y @theyahia/hh-mcp` — поиск резюме и вакансий
- `npx -y @theyahia/amocrm-mcp` — задачи для нанимающего менеджера
- `npx -y @theyahia/mts-exolve-mcp` — SMS и звонки кандидатам

## Переменные окружения
| Переменная | Сервер | Где получить |
|---|---|---|
| `HUNTFLOW_TOKEN` | huntflow-mcp | HuntFlow → Настройки → API |
| `HH_ACCESS_TOKEN` | hh-mcp | dev.hh.ru/admin → OAuth-токен |
| `AMOCRM_SUBDOMAIN` | amocrm-mcp | Ваш поддомен amoCRM (company.amocrm.ru) |
| `AMOCRM_ACCESS_TOKEN` | amocrm-mcp | amoCRM → Настройки → Интеграции → OAuth |
| `MTS_EXOLVE_TOKEN` | mts-exolve-mcp | exolve.ru → Личный кабинет |

## Шаги
1. Вызвать `list_vacancies` (huntflow) — получить открытые вакансии
2. Вызвать `search_resumes` (hh) — найти кандидатов по параметрам вакансии
3. Для топ-кандидатов вызвать `get_resume` (hh) — полные данные
4. Вызвать `search_applicants` (huntflow) — проверить, нет ли кандидата уже в ATS
5. Вызвать `create_task` (amocrm) — создать задачу нанимающему менеджеру на рассмотрение кандидатов
6. Вызвать `send_sms` (mts-exolve) — отправить SMS кандидату с приглашением на собеседование
7. Вызвать `add_note` (amocrm) — зафиксировать статус коммуникации

## Пример использования
«Запусти pipeline найма на вакансию Senior Go Developer: найди кандидатов, создай задачу менеджеру, разошли приглашения»

## Обработка ошибок
- Если HuntFlow недоступен → вести кандидатов только в amoCRM
- Если SMS не отправилось → записать ошибку в заметку amoCRM, предложить повторить
- Если кандидат уже в ATS → пропустить, сообщить о дубликате

## Ожидаемый результат
Отчёт по pipeline: найдено N кандидатов, отобрано M, создана задача в amoCRM, отправлено K приглашений по SMS. Список кандидатов с контактами и статусами.
