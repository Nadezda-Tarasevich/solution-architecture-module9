### Стратегия наблюдаемости (Observability Strategy) — Africa Delivery



1. #### Цель и принципы


**Цель**

Обеспечить полную наблюдаемость платформы Africa Delivery для:

* Быстрого детектирования и диагностики инцидентов (MTTD ≤ 1 минута)
* Измерения и контроля выполнения SLO (SLO-PAY-001 — SLO-PAY-006, SLO-NOT-001 — SLO-NOT-008)
* Предоставления дашборда для руководства с обновлением раз в минуту
* Снижения среднего времени восстановления (MTTR) до 15 минут

**Принципы**

* Наблюдаемость с первого дня — метрики, логи и трейсы внедряются одновременно с кодом, а не после.
* Единая панель управления — Grafana как единая точка входа для всех данных наблюдаемости.
* OpenTelemetry как стандарт — vendor-neutral формат для сбора метрик, логов и трейсов.
* Metric-first подход — сначала метрики (для алертов и дашбордов), затем логи (для диагностики), затем трейсы (для глубокого анализа).
* Связь с SLO — каждая метрика привязана к SLI и SLO. Бизнес-метрики («сколько заказов») так же важны, как технические («сколько 5xx ошибок»).
2. #### Четыре золотых сигнала 

|Сигнал|Описание|Пример метрики (корректный PromQL/название)|Связанный SLI|Инструмент|
|-|-|-|-|-|
|Задержка (Latency)|Время ответа сервиса — 95-й перцентиль времени обработки HTTP-запросов к модулю каталога.|histogram\_quantile(0.95, sum(rate(http\_request\_duration\_seconds\_bucket{service="catalog"}\[5m])) by (le))|SLI-PAY-002 (время платежа), QAS-PERF-001 (latency P95)|Prometheus, Jaeger|
|Трафик (Traffic)|Интенсивность входящих HTTP-запросов к сервису оплаты (число запросов в секунду).|rate(http\_requests\_total{service="payment"}\[1m])|SLI-PAY-006 (пропускная способность), QAS-THR-003 (TPM)|Prometheus|
|Ошибки (Errors)|Доля HTTP-ответов с кодом 5xx от общего числа запросов к сервису оплаты.|sum(rate(http\_requests\_total{service="payment", status=\~"5.."}\[5m])) / sum(rate(http\_requests\_total{service="payment"}\[5m]))|SLI-PAY-001 (доступность), QAS-AVAIL-001|Prometheus, Loki|
|Насыщенность (Saturation)|Отношение используемой памяти контейнера к лимиту памяти для модуля каталога.|container\_memory\_usage\_bytes{pod=\~"catalog-.*"} / container\_spec\_memory\_limit\_bytes{pod=\~"catalog-.*"}|NFR-004 (масштабируемость), QAS-SCAL-001|Prometheus, Kubernetes Metrics Server|

3. #### Архитектура наблюдаемости



Схема приложена отдельно в файле observability.png/puml



#### 4\. Метрики


4.1 Технические метрики (для SRE/DevOps)
---

|Категория|Метрика|Тип|Источник|Алерт (условие)|Связанный SLI/SLO|
|-|-|-|-|-|-|
|Доступность|probe\_success{service="catalog"}|Gauge|Blackbox Exporter|Если = 0 > 1 мин|SLO-PAY-001|
|Доступность|rate(http\_requests\_total{service="payment", status=\~"5.."}\[5m]) / rate(http\_requests\_total{service="payment"}\[5m])|Gauge|OpenTelemetry SDK|Rate > 0,05% (0,0005) за 5 мин|SLO-PAY-001|
|Latency|histogram\_quantile(0.95, sum(rate(http\_request\_duration\_seconds\_bucket{service="catalog"}\[5m])) by (le))|Gauge|OpenTelemetry SDK|> 500 мс за 5 мин|NFR-005|
|Latency|histogram\_quantile(0.95, sum(rate(http\_request\_duration\_seconds\_bucket{service="payment"}\[5m])) by (le))|Gauge|OpenTelemetry SDK|> 5 сек за 5 мин|SLO-PAY-002|
|Latency (уведомления)|histogram\_quantile(0.95, sum(rate(notification\_delivery\_duration\_seconds\_bucket\[5m])) by (le))|Gauge|OpenTelemetry SDK|> 30 сек за 5 мин|SLO-NOT-004|
|Traffic|rate(http\_requests\_total{service="catalog"}\[1m])|Gauge|Prometheus|> 80% от лимита (800 RPS)|NFR-006|
|Errors|`rate(http\_requests\_total{service=\~"catalog|payment|notification", status=\~“5…”}\[5m])`|Gauge|Prometheus|
|Saturation (Memory)|container\_memory\_usage\_bytes{container="catalog"} / container\_spec\_memory\_limit\_bytes{container="catalog"}|Gauge|Kubernetes Metrics Server|> 85%|NFR-004|
|Saturation (CPU)|rate(container\_cpu\_usage\_seconds\_total{container="catalog"}\[5m]) / container\_spec\_cpu\_quota{container="catalog"}|Gauge|Kubernetes Metrics Server|> 80%|NFR-004|
|БД — активные соединения|pg\_stat\_activity\_count{datname="africa\_delivery"}|Gauge|PostgreSQL Exporter|> 80% от max\_connections|NFR-004|
|БД — репликация|pg\_replication\_lag\_bytes|Gauge|PostgreSQL Exporter|> 100 MB за 5 мин|NFR-003 (RPO)|
|БД — время запроса (P95)|histogram\_quantile(0.95, sum(rate(pg\_query\_duration\_seconds\_bucket\[5m])) by (le))|Gauge|PostgreSQL Exporter|> 200 мс за 5 мин|NFR-005|
|Очереди (NATS) — глубина|nats\_subscription\_pending{subscription="orders"}|Gauge|NATS Exporter|> 1 000|SLO-NOT-004|
|Платежи — успешность|rate(payment\_transactions\_total{status="success"}\[5m]) / (rate(payment\_transactions\_total\[5m]) > 0)|Gauge|OpenTelemetry SDK|< 95% за 5 мин (при RPS > 0)|SLO-PAY-003|
|Платежи — время авторизации|histogram\_quantile(0.95, sum(rate(payment\_authorization\_duration\_seconds\_bucket{provider="flutterwave"}\[5m])) by (le))|Gauge|OpenTelemetry SDK|> 5 сек за 5 мин|SLO-PAY-002|
|Платежи — failover|rate(payment\_provider\_failover\_total\[1h])|Gauge|OpenTelemetry SDK|> 3 за 1 час|NFR-019|
|Уведомления — SMS доставка|rate(notifications\_total{channel="sms", type="transactional", status="failed"}\[7d]) / rate(notifications\_total{channel="sms", type="transactional"}\[7d])|Gauge|OpenTelemetry SDK|> 2% за 7 дней|SLO-NOT-001|
|Уведомления — WhatsApp доставка|rate(notifications\_total{channel="whatsapp", type="transactional", status="failed"}\[7d]) / rate(notifications\_total{channel="whatsapp", type="transactional"}\[7d])|Gauge|OpenTelemetry SDK|> 1% за 7 дней|SLO-NOT-002|
|Уведомления — Push доставка|rate(notifications\_total{channel="push", type="transactional", status="failed"}\[7d]) / rate(notifications\_total{channel="push", type="transactional"}\[7d])|Gauge|OpenTelemetry SDK|> 5% за 7 дней|SLO-NOT-003|
|Уведомления — compliance|rate(notifications\_total{consent\_check="failed"}\[5m])|Gauge|OpenTelemetry SDK|> 0 за 5 мин|SLO-NOT-006|
|Уведомления — спам|rate(notifications\_total{type="marketing", consent="without"}\[5m])|Gauge|OpenTelemetry SDK|> 0 за 5 мин|SLO-NOT-007|
|Кэш (In-Memory) — hit ratio|rate(cache\_hits\_total{service="catalog"}\[5m]) / (rate(cache\_hits\_total{service="catalog"}\[5m]) + rate(cache\_misses\_total{service="catalog"}\[5m]))|Gauge|OpenTelemetry SDK|< 80%|NFR-005|



###### 4.2 Структура лога (формат JSON)

{
"timestamp": "2026-08-12T14:30:00.123Z",
"level": "ERROR",
"service": "payment",
"trace\_id": "abc123def456",
"span\_id": "span789",
"message": "Payment gateway returned 500 after 3 retries",
"attributes": {
"order\_id": "ORD-20260812-00001",
"payment\_provider": "Flutterwave",
"amount": 25.00,
"currency": "KES",
"retry\_count": 3,
"error\_code": "GATEWAY\_TIMEOUT"
}
}

###### 4.3 Хранение логов

|Тип лога|Retention|Хранилище|Комментарий|
|-|-|-|-|
|ERROR + WARN|90 дней|Loki|Для анализа инцидентов|
|INFO (бизнес-события)|30 дней|Loki|Для аудита и отчётности|
|DEBUG|7 дней|Loki|Включается только при инцидентах|
|Аудит доступа к PII|365 дней|Loki (отдельный tenant)|Требование NDPR|

#### 5\. Распределённая трассировка (Distributed Tracing)

**Цели**
Отслеживание запроса через модули монолита → внешние API (Flutterwave, Twilio, Sendbox)
Измерение времени выполнения каждого шага внутри запроса
Быстрая диагностика «slow spots» в архитектуре


5.1 Сэмплинг

---

|тип запроса|Частота сэмплирования|Инструмент|
|-|-|-|
|Запросы с ошибкой (status 5xx)|100%|Head-based sampling (OpenTelemetry)|
|Платёжные транзакции|100% (для аудита)|Head-based sampling|
|Запросы каталога (успешные)|10% (Head-based) + Tail-based для медленных > 500 мс|OpenTelemetry Collector + tail sampling|
|Фоновые задачи (NATS)|5%|Head-based sampling|
|Health checks|0% (исключены)|Фильтр в OpenTelemetry SDK|

###### 

###### 5.2 Ключевые spans

|Span|Описание|Родительский span|Ожидаемая длительность|Тип|Связанный SLO|
|-|-|-|-|-|-|
|POST /api/orders|Создание заказа|—|< 2 сек|Синхронный|SLO-PAY-002|
|payment.authorize|Авторизация платежа|POST /api/orders|< 3 сек |Синхронный (с таймаутом)|SLO-PAY-002|
|payment.confirm\_callback|Обработка webhook|payment.authorize|< 200 мс|Асинхронный|SLO-PAY-002|
|notification.send\_sms|Отправка SMS|POST /api/orders|< 3 сек |Асинхронный (фоновая задача)|SLO-NOT-004|
|notification.send\_whatsapp|Отправка WhatsApp|NATS consumer|< 3 сек|Асинхронный|SLO-NOT-004|
|catalog.search|Поиск товаров|GET /api/catalog|< 500 мс|Синхронный|NFR-005|
|db.query.products|Запрос к PostgreSQL|catalog.search|< 100 мс|Синхронный|NFR-005|
|payment.refund|Возврат средств|POST /api/refunds|< 30 мин|Асинхронный (задача в очереди)|SLO-PAY-004|
|catalog.cache\_hit|Проверка кэша|catalog.search|< 5 мс|Синхронный|NFR-005|

#### 6\. Дашборды (Grafana)

###### 6.1 Дашборды для SRE/DevOps

|Дашборд|Назначение|Данные|Частота обновления|
|-|-|-|-|
|Service Overview|Общее состояние всех сервисов (4 золотых сигнала)|Prometheus|10 секунд|
|Database|Состояние PostgreSQL (connections, replication lag, slow queries)|PG Exporter|10 секунд|
|Payment Gateway|Статус интеграции с Flutterwave, успешность транзакций, latency|OpenTelemetry + Business metrics|10 секунд|
|Notifications|Доставка уведомлений по каналам (SMS, WhatsApp, Push)|OpenTelemetry + Logs|10 секунд|
|SLO Status|Текущий статус каждого SLO и бюджет ошибок|Prometheus + SLO-reporter|1 минута|
|Kubernetes|Состояние кластера (pods, nodes, resource usage)|K8s Metrics Server|10 секунд|

###### 6.2 Дашборды для бизнеса

|Дашборд|Назначение|Данные|Частота обновления|
|-|-|-|-|
|CEO Dashboard|Ключевые метрики для руководства (заказы, GMV, пользователи, продавцы)|Business metrics|1 минута|
|Sales Dashboard|Детальная аналитика продаж (по категориям, по регионам)|PostgreSQL|1 час|
|SLA Compliance|Выполнение SLA перед партнёрами и клиентами|Prometheus + SLO-reporter|1 день|

#### 7\. Алерты

###### Категории алертов

|Категория|Приоритет|Канал|Время реакции|Условие срабатывания (пример)|Пример|
|-|-|-|-|-|-|
|P1 — Critical|P1|PagerDuty (звонок) + SMS + Slack|< 5 минут|SLO нарушен или риск немедленной потери выручки|«Payment gateway — 100% errors, все платежи отклоняются»|
|P2 — High|P2|PagerDuty (уведомление) + Slack|< 15 минут|Значительное ухудшение производительности, но сервис работает|«Database replication lag > 10 секунд»|
|P3 — Medium|P3|Slack (канал #alerts)|< 1 часа|Нештатная ситуация без немедленного влияния на пользователей|«NATS queue depth > 10 000 сообщений»|
|P4 — Warning|P4|Slack (канал #low-priority, опционально email)|< 24 часа|Предупреждение о приближении к лимиту|«Memory usage > 80% — рассмотреть масштабирование»|





#### 8\. Связь метрик с SLO (SLI → SLO → Дашборд)

|SLI|Метрика (PromQL)|SLO|Дашборд|Алерт (приоритет)|
|-|-|-|-|-|
|SLI-PAY-001 (Доступность)|`sum(rate(http\_requests\_total{service=“payment”, status=\~"2…|3…|4…"}\[5m])) / sum(rate(http\_requests\_total{service=“payment”}\[5m]))`|SLO-PAY-001 (≥ 99,95%)|
|SLI-PAY-002 (Latency P95)|histogram\_quantile(0.95, sum(rate(http\_request\_duration\_seconds\_bucket{service="payment"}\[5m])) by (le))|SLO-PAY-002 (≤ 5 сек)|Payment Gateway|P2 — если > 5 сек за 5 мин|
|SLI-PAY-003 (Success Rate)|sum(rate(payment\_transactions\_total{provider!\~"", status="success"}\[5m])) / (sum(rate(payment\_transactions\_total{provider!\~""}\[5m])) > 0)|SLO-PAY-003 (≥ 95%) за скользящие 7 дней|Payment Gateway|P2 — если < 95% за 5 мин (ведёт к нарушению 7-дневного SLO)|
|SLI-PAY-004 (Refund Latency)|histogram\_quantile(0.95, sum(rate(refund\_duration\_seconds\_bucket\[5m])) by (le))|SLO-PAY-004 (≤ 30 мин)|Payment Gateway|P3 — если > 30 мин за 5 мин|
|SLI-PAY-005 (Data Consistency)|rate(reconciliation\_mismatch\_total\[1h]) — количество расхождений за час|SLO-PAY-005 (= 0 расхождений)|Payment Gateway|P1 — если > 0 за 1 час|
|SLI-NOT-001 (SMS Delivery Rate)|sum(rate(notifications\_total{channel="sms", type="transactional", status="delivered"}\[7d])) / sum(rate(notifications\_total{channel="sms", type="transactional"}\[7d]))|SLO-NOT-001 (≥ 98%) за скользящие 7 дней|Notifications|P2 — если < 98% за 7 дней|
|SLI-NOT-002 (WhatsApp Delivery Rate)|`sum(rate(notifications\_total{channel=“whatsapp”, type=“transactional”, status=\~"sent|delivered|read"}\[7d])) / sum(rate(notifications\_total{channel=“whatsapp”, type=“transactional”}\[7d]))`|SLO-NOT-002 (≥ 99%) за скользящие 7 дней|
|SLI-NOT-003 (Push Delivery Rate)|sum(rate(notifications\_total{channel="push", type="transactional", status="delivered"}\[7d])) / sum(rate(notifications\_total{channel="push", type="transactional"}\[7d]))|SLO-NOT-003 (≥ 95%) за скользящие 7 дней|Notifications|P3 — если < 95% за 7 дней|
|SLI-NOT-004 (Notification Latency P95)|histogram\_quantile(0.95, sum(rate(notification\_delivery\_duration\_seconds\_bucket\[5m])) by (le))|SLO-NOT-004 (≤ 30 сек)|Notifications|P2 — если > 30 сек за 5 мин|
|SLI-NOT-005 (API Availability)|`sum(rate(http\_requests\_total{service=“notification”, status=\~"2…|3…|4…"}\[5m])) / sum(rate(http\_requests\_total{service=“notification”}\[5m]))`|SLO-NOT-005 (≥ 99,9%)|
|SLI-NOT-006 (Channel Accuracy)|rate(notifications\_total{consent\_check="failed"}\[5m])|SLO-NOT-006 (= 0 нарушений)|Notifications / Compliance|P1 — если > 0 за 5 мин|
|SLI-NOT-007 (Spam Rate)|rate(notifications\_total{type="marketing", consent="without"}\[5m])|SLO-NOT-007 (= 0 нарушений)|Notifications / Compliance|P1 — если > 0 за 5 мин|



9. Бюджет на наблюдаемость

   ---

|Инструмент|Модель оплаты|Стоимость/мес (MVP)|Комментарий|
|-|-|-|-|
|Prometheus|Open Source (бесплатно)|$0|В составе K8s кластера (kube-prometheus-stack)|
|Grafana|Open Source (бесплатно)|$0|1 инстанс, 3 дашборда|
|Loki|Open Source (бесплатно)|$0|S3-хранилище для логов (включено в бюджет S3)|
|Tempo|Open Source (бесплатно)|$0|5% сэмплинг — минимальное хранилище|
|OpenTelemetry Collector|Open Source (бесплатно)|$0|В составе пода (sidecar + deployment)|
|PagerDuty|Freemium (10 users)|$0|Команда 6 человек — входит в бесплатный план|
|Synthetic Monitoring (Checkly)|Free tier (50 checks/мес)|$0|Для проверки FCP < 2 сек|
|Итого||$0/мес|MVP — без дополнительных затрат на наблюдаемость|



#### 10\. Допущения

|Допущение|Источник|Критично для вывода|
|-|-|-|
|Prometheus + Grafana входят в kube-prometheus-stack|Стандартная практика|Да — $0 для MVP|
|OpenTelemetry SDK не добавляет значимой задержки (< 1%)|OpenTelemetry документация|Да — если > 5%, отключить сэмплинг для DEBUG|
|Loki + Tempo вписываются в существующий бюджет S3 ($5/мес за 10GB)|Оценка|Да — для MVP объём логов < 1GB/день|

#### 11\. Триггеры пересмотра

#### 

|Триггер|Условие|Действие|Обоснование|
|-|-|-|-|
|Рост объёма логов > 10 GB/день|Loki storage cost > $50/мес|Внедрение агрегации логов (снижение детализации). Уменьшение retention для DEBUG-логов с 7 до 3 дней.|При росте трафика объём логов растёт линейно. Бесплатный лимит Loki (S3-хранилище) может быть превышен.|
|P95 latency OpenTelemetry SDK > 5% от общего времени ответа|Инструментация добавляет > 5% к latency сервиса|Отключение DEBUG-логов в production. Снижение частоты сэмплирования с 10% до 5% для успешных запросов. Переход на head-based sampling вместо tail-based.|OpenTelemetry SDK может влиять на производительность при высоком сэмплинге. Компромисс: наблюдаемость vs скорость.|
|Появился бюджет на коммерческие инструменты|CFO одобрил Datadog/NewRelic/Sentry ($500+/мес)|Миграция с Open Source (Prometheus + Loki + Tempo) на коммерческие решения. Сохранение Grafana как единой панели управления.|Коммерческие инструменты снижают operational overhead, но увеличивают TCO. Решение принимается при появлении бюджета.|
|MTTD > 5 минут (цель — 1 минута)|Среднее время детектирования инцидента превышает 5 минут в течение недели|Оптимизация Prometheus rules (добавление более агрессивных алертов). Увеличение частоты сбора метрик (с 15 сек до 5 сек для критических сервисов). Добавление Synthetic Monitoring.|MTTD > 5 минут означает, что алерты настроены недостаточно чувствительно. Требуется анализ и донастройка.|
|Новый тип внешней интеграции (например, Telegram API, Apple Pay)|Добавление нового канала связи или платёжного метода|Добавление новых метрик, дашбордов и алертов для нового канала. Расширение SLO-реестра.|Наблюдаемость должна покрывать все интеграции с первого дня эксплуатации.|
|Изменение требований к SLO (например, 99,99% для оплаты)|Инвестор или бизнес требуют повышения SLO|Пересмотр порогов алертов. Добавление Synthetic Monitoring для нового SLO. Пересчёт бюджета ошибок.|Ужесточение SLO требует более точных метрик и более чувствительных алертов.|
|Обнаружено расхождение между метриками и бизнес-отчётностью|Бизнес-метрики (GMV, число заказов) расходятся с данными из мониторинга|Аудит корректности сбора метрик (OpenTelemetry SDK). Проверка обработки бизнес-событий. Исправление багов в инструментации.|Расхождение метрик подрывает доверие к наблюдаемости. Требуется немедленное расследование.|
|Команда выросла > 10 человек|Количество инженеров превышает 10|Разделение дашбордов по командам. Внедрение team-level SLO. Настройка multi-tenant Grafana.|При росте команды единая панель управления перестаёт быть удобной. Требуется разделение по зонам ответственности.|



---

