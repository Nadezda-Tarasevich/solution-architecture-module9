## Маппинг Capability → Сервисы — Africa Delivery

|Capability (L2)|Продукт / Сервис|Владелец (команда / роль)|Внешняя зависимость|
|-|-|-|-|
|Создание и ведение каталога|Модуль «Каталог» (Go, внутри монолита)|Команда разработки (backend)|PostgreSQL|
|Поиск и навигация|Модуль «Поиск» (Go, внутри монолита) + PostgreSQL (GIN-индексы, триграммы)|Команда разработки (backend)|PostgreSQL|
|Управление контентом (фото, описание)|Модуль «Медиа» (Go, внутри монолита) + S3 (AWS) + CDN (CloudFront)|Команда разработки (backend)|AWS S3, CloudFront|
|Ценообразование и акции|Модуль «Цены» (Go, внутри монолита) + Redis (кэш)|Команда разработки (backend)|—|
|Корзина и оформление заказа|Модуль «Корзина» (Go, внутри монолита) + PWA|Команда разработки (backend + frontend)|—|
|Обработка заказов|Модуль «Заказы» (Go, внутри монолита)|Команда разработки (backend)|PostgreSQL|
|Возвраты и споры|Модуль «Возвраты» (Go, внутри монолита) + PWA|Команда разработки (backend + frontend)|Flutterwave API (refund)|
|Отслеживание заказов (track \& trace)|Модуль «Логистика» (Go, внутри монолита) + Sendbox/Sendy API|Команда разработки (backend)|Sendbox API (Нигерия), Sendy API (Кения)|
|Приём платежей|Модуль «Платежи» (Go, внутри монолита) + Flutterwave API (основной) + Paystack API (резервный)|Команда разработки (backend)|Flutterwave API, Paystack API, M-Pesa API|
|Выплаты продавцам|Модуль «Выплаты» (Go, внутри монолита) + Flutterwave API (payout)|Команда разработки (backend)|Flutterwave API (payout)|
|Возвраты (refunds)|Модуль «Платежи» (refund flow)|Команда разработки (backend)|Flutterwave API (refund)|
|Управление комиссиями|Модуль «Комиссии» (Go, внутри монолита)|Команда разработки (backend)|—|
|Финансовая отчётность|Модуль «Отчёты» (Go, внутри монолита) + Metabase (BI)|Команда разработки (backend) + CFO|—|
|Управление доставкой|Модуль «Логистика» (Go, внутри монолита) + Sendbox/Sendy API|Команда разработки (backend)|Sendbox API (Нигерия), Sendy API (Кения)|
|ПВЗ (пункты выдачи)|Модуль «Логистика» + PWA (карта ПВЗ) + Sendbox/Sendy API (данные о ПВЗ)|Команда разработки (backend + frontend)|Sendbox API (Нигерия), Sendy API (Кения)|
|Отслеживание курьеров|Модуль «Логистика» (Go) + Sendbox/Sendy API (GPS-координаты)|Команда разработки (backend)|Sendbox API (Нигерия), Sendy API (Кения)|
|Онбординг покупателей|PWA (форма регистрации) + Модуль «Пользователи» (Go)|Команда разработки (frontend + backend)|—|
|Онбординг продавцов (WhatsApp, USSD)|WhatsApp Business API + USSD-модуль (Go) + Модуль «Продавцы» (Go)|Команда разработки (backend)|WhatsApp Business API|
|Управление профилем и согласиями|Модуль «Пользователи» (Go) + Модуль «Согласия» (Go)|Команда разработки (backend)|—|
|Верификация (KYC)|Модуль «KYC» (Go) + Flutterwave KYC API / сторонний сервис|Команда разработки (backend)|Flutterwave KYC API / VerifyMe / Prembly|
|Поддержка пользователей|Zendesk (SaaS)|Support Team (CEO + временные агенты)|Zendesk|
|Уведомления (SMS, WhatsApp, Push)|Модуль «Уведомления» (Go) + Twilio API + WhatsApp Business API + PWA Push API + NATS (очередь)|Команда разработки (backend)|Twilio API, WhatsApp Business API, Firebase (Push)|
|Маркетинговые кампании|Meta Ads (Facebook/Instagram), TikTok Ads, радио, билборды|София Алмейда (Head of Marketing)|Meta Ads API, TikTok Ads API|
|Программа лояльности|Модуль «Лояльность» (Go) + PostgreSQL (баллы). Блокчейн — отложено (v2)|Команда разработки (backend)|—|
|Рекомендации и персонализация|Модуль «Рекомендации» (Go, базовые — ручные правила). ML — отложено (v2)|Команда разработки (backend)|—|
|Live-стримы|Отложено до v2 (Bambuser / TalkShopLive)|CEO / Маркетинг|Bambuser / TalkShopLive (v2)|
|Дашборды для руководства|Grafana + Prometheus + PostgreSQL (business metrics)|Команда разработки (backend) + CEO/инвестор (пользователи)|—|
|Бизнес-аналитика|Metabase (BI) + PostgreSQL (data warehouse)|Команда разработки (backend) + CFO|—|
|Административный бэк-офис|PWA (admin panel) + Модуль «Admin» (Go)|Команда разработки (frontend + backend)|—|
|Антифрод и безопасность|Модуль «Антифрод» (Go, базовые правила). ML — отложено (v2)|Команда разработки (backend)|—|
|API для партнёрских интеграций|GraphQL API (Go, gateway)|Команда разработки (backend)|—|
|Управление согласиями (POPIA)|Модуль «Согласия» (Go) + PostgreSQL (append-only log)|Команда разработки (backend) + Юрист|—|
|Локализация данных (NDPR)|Модуль «Геозонирование» (Go, routing rules) + On-prem кластер (Нигерия) + AWS af-south-1 (ЮАР)|Команда разработки (backend) + DevOps|MainOne (Нигерия), AWS af-south-1|
|Аудит и логирование|OpenTelemetry + Loki + PostgreSQL (audit log)|Команда разработки (backend) + DevOps|—|
|Юридическая отчётность|Модуль «Compliance Reports» (Go) + Metabase|Юрист + Команда разработки|—|
|Вычисления и хранение|AWS (af-south-1) + On-prem (Нигерия, Кения)|DevOps|AWS, MainOne (Нигерия), Africa Data Centres (Кения)|
|Наблюдаемость|Prometheus + Grafana + Loki + Tempo + OpenTelemetry|DevOps|—|
|CI/CD|GitLab CI + АргоCD|DevOps|—|
|Безопасность инфраструктуры|AWS WAF / Cloud Armor + Trivy + Vault|DevOps|AWS / GCP|



