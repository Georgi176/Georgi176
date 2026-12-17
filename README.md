# Привет! Я Георгий 👋

**Разработка Telegram-ботов под ключ • Backend & Автоматизация бизнеса (Python) • Linux & Системное программирование (C/C++)**

Помогаю бизнесу запускать надёжных Telegram-ботов для продаж, онлайн-записи, платных подписок и внутренней автоматизации — с чистой архитектурой, автотестами, защитой платежей и быстрым деплоем в Docker.

---

## 🤖 Коммерческие решения для Telegram

| Проект | Ниша / Задача для бизнеса | Ключевые технологии и фичи | CI Статус |
|---|---|---|---|
| **[🛍 tg-shop-bot](https://github.com/Georgi176/tg-shop-bot)** | Интернет-магазин и продажа цифровых товаров | Каталог, корзина, промокоды (`%` и фикс.), транзакционный учёт остатков в SQLite, `/stats`, Docker | ![CI](https://github.com/Georgi176/tg-shop-bot/actions/workflows/ci.yml/badge.svg) |
| **[💈 tg-booking-crm](https://github.com/Georgi176/tg-booking-crm)** | Онлайн-запись и мини-CRM (салоны, барбершопы, клиники, услуги) | Умный расчёт свободных слотов без накладок, учёт перерывов и длительности услуг, отмена в 1 клик, расписание на день | ![CI](https://github.com/Georgi176/tg-booking-crm/actions/workflows/ci.yml/badge.svg) |
| **[🔐 tg-paywall-bot](https://github.com/Georgi176/tg-paywall-bot)** | Платный доступ в закрытые каналы и VIP-клубы | Биллинг тарифов, `HMAC-SHA256` проверка платёжных вебхуков, идемпотентность, реферальные бонусы, автопродление | ![CI](https://github.com/Georgi176/tg-paywall-bot/actions/workflows/ci.yml/badge.svg) |

---

## ⚙️ Системное программирование и алгоритмы (C11 / Linux)

Фундаментальная инженерная база — сетевые серверы, хранение данных в памяти, POSIX-сокеты, работа с памятью без утечек (`Valgrind` / `cppcheck`, `CMake + CTest`):

- **[⚡ memkv-c](https://github.com/Georgi176/memkv-c)** — высокопроизводительное in-memory Key-Value хранилище и TCP-сервер (`poll()`) на C11 (хеш-таблица FNV-1a с динамическим рехешированием, TTL, журнал AOF).
- **[🌐 picohttpd-c](https://github.com/Georgi176/picohttpd-c)** — HTTP/1.1 сервер без внешних зависимостей на C11 (`poll()`, парсер запросов, защита от path-traversal, статические файлы и живой JSON API `/api/sys`).
- **[🖥 sysprobe-c](https://github.com/Georgi176/sysprobe-c)** — консольный инспектор Linux на C11 (`CPU`, `RAM`, процессы из `/proc`, `inode` и права доступа UNIX).
- **[🧮 c-algolab](https://github.com/Georgi176/c-algolab)** — библиотека и CLI на C11: побитовый анализ, порядок байтов CPU, динамический массив в куче и бинарный поиск (`CMake + CTest`).
- **[🔢 c-console-calculator](https://github.com/Georgi176/c-console-calculator)** — консольный калькулятор на C.

---

## 🛠 Технологический стек

- **Языки**: `Python 3.12+`, `C11`, `Bash`, `SQL`
- **Telegram & Backend**: Telegram Bot API, Inline-интерфейсы, платёжные Webhook-серверы (`HMAC-SHA256`), `SQLite`
- **Инфраструктура и качество**: `Linux`, `Docker`, `Docker Compose`, `GitHub Actions CI/CD`, `CMake`, `Makefile`, `Valgrind`, `cppcheck`
