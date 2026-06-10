# 🚗 AutoTune Studio

> Digital-стек под ключ для тюнинг-ателье: сайт + Telegram-бот + n8n автоматизация + SEO

## 📋 О проекте

Готовый продукт для продажи владельцам тюнинг-ателье в Беларуси. Включает:
- **Красивый лендинг** (Next.js + Tailwind) с портфолио и формой записи
- **Telegram-бот** для приёма заявок 24/7, показа прайса, записи на услуги
- **n8n автоматизацию** — маршрут заявок, CRM, follow-up напоминания
- **SEO-контент на автопилоте** — AI-генерация статей для Google-трафика
- **Аналитику** — Яндекс.Метрика + GA4 + дашборды

## 📁 Структура

```
autotune-studio/
├── docs/                           # 📄 Документация
│   ├── 01-BUSINESS-PLAN.md         # Бизнес-план + анализ рынка + цены
│   ├── 02-SALES-GUIDE.md           # Как продавать (скрипты, возражения)
│   ├── 03-MARKET-RESEARCH.md       # Исследование рынка (101 агент, 19 источников)
│   ├── 04-COMPETITOR-DATABASE.md   # База конкурентов Минска для outreach
│   └── 05-ARCHITECTURE.md          # Техническая архитектура + стек
├── landing/                        # 🌐 Next.js лендинг (TODO)
├── bot/                            # 🤖 Telegram-бот (TODO)
├── n8n/                            # ⚙️ n8n workflows (TODO)
└── README.md                       # Этот файл
```

## 📊 Ключевые цифры

| Пакет | Цена клиенту | Себестоимость | Прибыль |
|-------|-------------|--------------|---------|
| СТАРТ (лендинг + бот) | 1 500 BYN | ~50 BYN | ~1 450 BYN |
| БИЗНЕС (+ n8n + CRM) | 3 200 BYN | ~150 BYN | ~3 050 BYN |
| ПРЕМИУМ (полный стек) | 6 500 BYN | ~300 BYN | ~6 200 BYN |

## 🛠 Стек

- **Лендинг:** Next.js 14+ / Tailwind CSS / shadcn/ui / Framer Motion
- **Бот:** Node.js / grammY / Supabase
- **Автоматизация:** n8n / OpenAI API
- **SEO:** next-seo / schema.org / автогенерация контента

## 🚀 Быстрый старт

```bash
# Лендинг
cd landing && npm install && npm run dev

# Бот
cd bot && npm install && npm run dev

# n8n
docker compose up -d
```

## 📝 Статус

- [x] Исследование рынка
- [x] Бизнес-план
- [x] Стратегия продаж
- [x] Техническая архитектура
- [ ] Лендинг (Next.js)
- [ ] Telegram-бот
- [ ] n8n workflows
- [ ] SEO-контент пайплайн
- [ ] Аналитика

---

*Рынок: Минск, Беларусь | Репо: [github.com/pavelloyko/autotune-studio](https://github.com/pavelloyko/autotune-studio)*
