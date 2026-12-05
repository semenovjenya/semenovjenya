# Евгений

**Python Backend · AI Agents · Data Engineering**

Разрабатываю backend-сервисы, пайплайны данных и AI-агентов для e-commerce и автоматизации. Соединяю API, PostgreSQL, фоновые задачи и языковые модели в системы с проверяемыми результатами, сохранением состояния и контролем действий.

Основной фокус — Python и архитектура backend. В проектах также работаю с SQL-аналитикой, оркестрацией, тестированием и интеграцией веб-интерфейсов.

## Проекты

| Проект | Что решает | Что можно оценить в коде |
| --- | --- | --- |
| [E-commerce AI Backend](https://github.com/semenovjenya/ecommerce-ai-backend) · private | Анализ продаж, рекламы, цен, финансов и запасов; подготовка решений | FastAPI, Redis/RQ, доменные агенты, финансовые расчёты, approval, idempotency и аудит |
| [E-commerce LangGraph Migration](https://github.com/semenovjenya/ecommerce-langgraph-migration) · private | Выделение агентского runtime из backend и управление состоянием workflow | Пять subgraphs, типизированный state, checkpoints, HTTP tool adapters, ограничения исследовательских вызовов |
| [Wildberries Data Platform](https://github.com/semenovjenya/ETL-WB-portfolio) · private | Сбор данных маркетплейса, SQL-витрины и прогнозирование | Python ETL, Airflow DAG, PostgreSQL, upsert, контроль свежести, ML-прогнозы и pgvector |
| [WB Niche Analysis Automation](https://github.com/semenovjenya/wb-niche-analysis-automation) · private | Автоматический сбор данных для анализа ниш и сравнения карточек Wildberries | Playwright, TypeScript/Node.js, Airflow DAG, PostgreSQL, сохранение исходных API-ответов и HTML-отчёты |
| [Telegram AI Automation](https://github.com/semenovjenya/telegram-ai-automation) | AI-ассистент и сценарии аналитики, размещений и партнёрств в Telegram | LangGraph, FastAPI, Next.js BFF, tenant isolation, история диалогов и demo без внешних credentials |
| [Langfuse Integration](https://github.com/semenovjenya/ai-ecom-langfuse) · private | Наблюдаемость запросов, инструментов и LLM-вызовов в AI-ECOM | Python, Langfuse/OpenTelemetry, вложенные traces, usage и стоимость, управление промптом и фильтрация payload |
| [AI-ECOM MCP](https://github.com/semenovjenya/ai-ecom-mcp) · private | Подключение исследовательских инструментов AI-KAM к Codex через MCP | Python-пакет запуска stdio-сервера, конфигурация подключения и проверка совместимости с backend |
| [WEB-UI-ECOM](https://github.com/semenovjenya/WEB-UI-ECOM) · private | Основной интерфейс AI-ECOM для работы с чатом, отчётами, калькулятором и действиями | Интеграция экранов с backend, тесты чата и таблиц |
| [Task-UI-ECOM](https://github.com/semenovjenya/Task-UI-ECOM) · private | Отдельная доска AI-KAM для работы с задачами и просмотра карточек исполнения | Самостоятельная сборка приложения и подключение доски к основному UI через Docker Compose и nginx |
| [AI-ECOM Evidence Reports](https://github.com/semenovjenya/ecom-evidence-reports) · private | Сводит продажи, рекламу, финансы, цены и остатки в один отчёт с выбором периода и SKU | SQL по пяти витринам PostgreSQL, доступ только для чтения, интеграционные тесты на синтетических данных |
| [Meeting Planner](https://github.com/semenovjenya/meeting-planner) | Проверяет занятость участников при создании и переносе встреч | Java 17, Spring Boot, Next.js и тесты конфликтов расписания |

Проекты с пометкой `private` доступны только пользователям с выданными правами; это относится и к ссылкам на их документацию и примеры ниже.

### Backend и бизнес-логика

В [ecommerce-ai-backend](https://github.com/semenovjenya/ecommerce-ai-backend) разделены получение фактов, численные расчёты, модельные объяснения и исполнение действий. Долгие задачи выполняются через workers; результаты и события сохраняются в PostgreSQL. Для управленческих действий предусмотрены согласование, проверка ограничений и защита от повторного исполнения.

Основное приложение развивается в [Backend-ECOM](https://github.com/semenovjenya/Backend-ECOM). У него есть [веб-интерфейс](https://github.com/semenovjenya/WEB-UI-ECOM) и [отдельная доска задач](https://github.com/semenovjenya/Task-UI-ECOM). Все три репозитория приватные.

### Агентские системы и оптимизация

В [ecommerce-langgraph-migration](https://github.com/semenovjenya/ecommerce-langgraph-migration) показано, как пять доменных подграфов работают с общим состоянием исследования. Результаты отдельных шагов попадают в это состояние, а сохранённая контрольная точка позволяет продолжить выполнение после остановки.

### Инженерия данных

[ETL-WB-portfolio](https://github.com/semenovjenya/ETL-WB-portfolio) объединяет загрузку заказов, продаж, остатков, цен, рекламы и финансовых отчётов. Airflow управляет зависимостями и проверкой свежести, SQL формирует аналитические витрины, ML-слой рассчитывает прогнозы на семь дней. Предусмотрена конфигурация нескольких кабинетов продавцов.

### Автоматизация анализа ниш Wildberries

[WB Niche Analysis Automation](https://github.com/semenovjenya/wb-niche-analysis-automation) собирает метрики ниш, поисковые запросы и данные сравнения карточек из WB Partners. Единый Airflow DAG выгружает пулы по 50 SKU и последовательно обрабатывает сравнения по пять карточек. Playwright перехватывает загруженные страницей JSON-ответы; исходные данные и нормализованные метрики сохраняются в PostgreSQL с журналом запусков и шагов.

На этих данных генератор строит автономные HTML-отчёты с KPI ниш, динамикой показателей, фильтрами и таблицами SKU. При нормализации различаются нулевые и отсутствующие значения; выбор карточек защищён от повторного использования. Репозиторий приватный, доступ — по выданным правам.

### Автоматизация и интеграция интерфейса

В [telegram-ai-automation](https://github.com/semenovjenya/telegram-ai-automation) запрос проходит через Next.js BFF и authentication gateway к AI workflow. JWT хранится в HttpOnly-cookie, история разделяется по tenant, а live-репост требует структурированного подтверждения. Локальный пример показывает три маршрута агента без Telegram-аккаунта и OpenAI-ключа.

### Наблюдаемость и MCP

В [Langfuse Integration](https://github.com/semenovjenya/ai-ecom-langfuse) запросы, доменные инструменты и LLM-вызовы связываются в общую трассу через OpenTelemetry. Интеграция передаёт usage и стоимость из ответа провайдера, управляет версиями промпта и ограничивает содержимое телеметрии. Сбои наблюдаемости не меняют результат бизнес-функций.

[AI-ECOM MCP](https://github.com/semenovjenya/ai-ecom-mcp) предоставляет отдельный Python-пакет запуска исследовательского MCP `ai_kam_research` для Codex. Инструменты чтения данных, SQL, расчётов и исследования SKU исполняет существующий backend AI-ECOM. Совместимость проверяется сравнением ответов при прямом запуске сервера и через пакет.

Оба репозитория приватные; ссылки доступны пользователям с выданными правами.

## Технические навыки

| Направление | Инструменты и практики |
| --- | --- |
| Backend | Python, FastAPI, REST, asyncio, WebSocket/SSE, Redis/RQ |
| Данные | PostgreSQL, SQL, Airflow, ETL, аналитические витрины, pgvector |
| AI | LangGraph, LangChain, OpenAI Agents SDK, RAG, MCP, typed tools, checkpoints |
| Надёжность | Pytest, валидация контрактов, idempotency, обработка сбоев, проверка источников |
| Интеграция и эксплуатация | Docker Compose, Next.js/TypeScript BFF, Prometheus, Langfuse/LangSmith |

## Инженерный подход

- Сохраняю происхождение фактов и различаю нулевое значение, отсутствие данных и гипотезу.
- Финансовые формулы и разрешение внешних действий оставляю в бизнес-коде.
- Проверяю не только успешный сценарий, но и повторную доставку, сбои, ограничения доступа и восстановление.
- Измеряю оптимизации на воспроизводимых примерах и указываю их компромиссы.
- Для портфолио использую очищенные копии, синтетические данные и явное разделение demo и live-интеграций.

## С чего начать знакомство

**Python/backend:** [E-commerce AI Backend](https://github.com/semenovjenya/ecommerce-ai-backend) · private.  
**AI engineering:** [LangGraph runtime и оптимизация](https://github.com/semenovjenya/ecommerce-langgraph-migration) · private.  
**Data engineering:** [ETL и Airflow](https://github.com/semenovjenya/ETL-WB-portfolio) · private.\
**Интеграция продукта:** [Telegram AI Automation](https://github.com/semenovjenya/telegram-ai-automation) · [три офлайн-сценария без Telegram-аккаунта и ключа OpenAI](https://github.com/semenovjenya/telegram-ai-automation/blob/main/examples/offline_demo.py).

В README каждого проекта есть архитектура, команды запуска, результаты проверок и текущие ограничения.
