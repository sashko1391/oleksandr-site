# Довідник для агентів — parkinsandr.tech

> Винесено з `AGENTS.md` 2026-12-16 (ліміт Codex 32 КБ на `AGENTS.md`). Правила — у `AGENTS.md`; тут — довідка.
> Розділ «Стан SEO» — зріз 2026-10, історія; поточні правила SEO/GEO — `AGENTS.md`, «Schema і SEO/GEO».

## Структура (2026-09)
```
public/
├── index.html            ← головна: особиста (Ф3) — інтро + свіжі пости 4 розділів + один блок про роботу
├── 404.html (noindex) · robots.txt · sitemap.xml (67 URL) · feed.xml (RSS усього сайту)
├── journal/              ← «Журнал»: index (стрічка всіх 25 постів + фільтр жанрів, посилання на хаби)
├── journal/{slug}/       ← 25 постів: есеї, оповідання, пісні, щоденник, подорожі, рубрика Паркінсон
├── journal/vidbiy/{part}/ ← 5 сторінок повісті «Відбій»: largo, andante, allegro, presto, koda
├── parkinson/            ← хаб рубрики (Ф2) + `redaktsiina-polityka/` — редполітика рубрики
├── code/ · creative/     ← хаби «Код» і «Творчість» (Ф2)
├── blog/                 ← архів усіх статей (Ф2, не в меню)
├── blog/{slug}/          ← 14 статей: 6 для замовників, devlog-и, AI/SEO-кейси, кейс доставки, пілот «Взаємодопомога»
├── services/             ← хаб `/services/` (Ф1: послуги, кейси, ціни, FAQ, форма `#contact`)
├── services/{slug}/      ← 6 лендингів: nextjs, landing, internet-magazyn, ai, redesign, kyiv
├── projects/{slug}/      ← 6 кейсів
├── pricing/ · pro-mene/ (author page) · privacy/
├── {parkinson,code,creative,journal}/feed.xml ← фіди розділів (Ф4)
├── js/comments.v2.js · js/lead-form.v1.js · js/subscribe.v2.js · fonts/ (woff2) · images/ (WebP + JPG)
api/ (7 функцій) · lib/ (7 модулів) · scripts/ (14) · tests/ (30 файлів, 529 тестів) · db/ (міграції + `README.md`) · doc/
```
Індексів `/projects/` і `/blog/` немає; кейси й статті для замовників зібрано на `/services/`.

## Скрипти
- `node scripts/build-feed.mjs` — регенерує `public/feed.xml` + фіди розділів `public/{parkinson,code,creative,journal}/feed.xml`
- `npm run announce -- <розділ/slug> [--dry] [--only=tg|feed|email] [--force] [--note "…"]` — публікація поста:
  фіди + пост у Telegram-канал (`@parkinsandr`) + лист підписникам розділу. Секрети — з gitignored `.env`
  (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHANNEL_ID`, а для листів ще `DATABASE_URL`, `RESEND_API_KEY`,
  `EMAIL_HASH_SECRET`); стан Telegram — у gitignored `.announce-state.json`, стан листів — у таблиці
  `announcement_deliveries` по кожному отримувачу; невідомий прапорець зупиняє прогін; `--dry` нічого не шле
- `node scripts/inject-rss.mjs` — RSS `<link>` у `<head>`: загальний на всіх сторінках, крім 404; фід розділу —
  першим на хабі розділу та на його постах (ідемпотентно)
- `node scripts/inject-comments.mjs` — блок коментарів у journal + blog (ідемпотентно)
- `node scripts/inject-nav.mjs [--check]` — наскрізне меню на всіх сторінках (ідемпотентно; 404 не чіпає)
- `npm run check:links [-- --phase <name>]` — валідатор посилань (цілісність + політика фази, зараз `f2-done`);
  `--phase` — прогін іншої фази: показує, що ще треба перепривʼязати
- `node scripts/repoint-anchors.mjs [--phase f1|f2|f3] [--dry]` — міграції посилань: Ф1 (якорі головної),
  Ф2 (breadcrumbs → хаби), Ф3 (перейменування розділу в breadcrumbs) — усі виконані. План → перевірка
  (лічильники, семантичний diff JSON-LD, валідатор) → запис; якщо перевірка не пройшла, не пишеться нічого
  (сам запис файлів — послідовний, без відкату вже записаних). Ідемпотентні: повторний прогін — 0 змін
- `npm run smoke:forms [-- --screenshots <dir>]` — браузерний smoke всіх 7 лід-форм: успіх, відмова воркера,
  без JavaScript + специфіка `/services/` + форма коментарів на пості (слеш в API, таймаут, збій і відновлення
  Turnstile). Playwright + системний Chrome; воркер, API коментарів і Turnstile підмінено; не входить у `npm test`
- `npm run check:csp [-- --local | --base <url> | --only <path>]` — браузерна перевірка CSP: усі сторінки sitemap
  і реальна 404, коментарі й підписка з Turnstile, відео-фасад, лід-форма; падає на будь-якому порушенні чи зламаному
  заголовку, а також коли інтеграція сторінки (GA, Clarity, Plausible, Turnstile, YouTube, форма) так і не відпрацювала.
  Маяки, воркер, плеєр YouTube і медіа підмінено вже після перевірки CSP — без хітів і заявок
  `[enforced: tests/csp-check.test.js]`; не входить у `npm test`
- `npm run register:post -- <розділ/slug> [--dry]` — реєструє slug у таблиці `posts` (інакше коментарі
  віддають 404); `DATABASE_URL` — з gitignored `.env`, сторінка має існувати, повтор безпечний
- `scripts/indexnow.sh [paths]` — IndexNow (Bing/Yandex)
- `scripts/patreon-login.mjs`, `scripts/patreon-fetch.mjs <url>` — імпорт постів із Patreon (Playwright + системний Chrome)
- `db/*.sql` — міграції Supabase; порядок відтворення, статус кожного файлу (Applied / Reconstructed / Pending)
  і як застосувати на прод — у `db/README.md` `[enforced: tests/db-schema.test.js]`
- `deploy.sh`, `update.sh` — legacy (копіювання з ~/Downloads); фактичний деплой = git push

## Стан SEO (2026-10, якісно — цифри в gitignored baseline)
- **Добре:** унікальні title/description/canonical/OG; Article + BreadcrumbList з `@id`; robots.txt пускає AI-ботів;
  sitemap повний; RSS; self-hosted шрифти; a11y (skip link, `<main>`, WCAG AA); аналітика внизу `<body>`.
- 🔴 **Індексація:** після хабів, меню й 308-редиректів (21.09) в індексі вже більшість сайтмапа, журнал уперше
  отримав покази й кліки (замір 2026-10-07). Поза індексом лишаються переважно сервісні лендинги, два devlog-и
  та «Діагноз у 27»; без показів — більшість прози. Розбивка й дії — `doc/INDEXING_PLAN.md`, цифри — у
  gitignored `doc/baseline/` (правило 9).
- Комерційні запити не вийшли в топ-30; органіку дають особистий пост розробника (Джарвіс) і кейси за назвами клієнтів.
- Комерційні CTA ведуть на форму `/services/#contact`, лендинги — на хаб `/services/`; «напишіть мені» в постах про
  Паркінсон — на особистий Telegram (Ф1, крок 3). Від Ф2 жодна сторінка не залежить від якорів головної:
  breadcrumbs ведуть на хаби (`f2-done`), тож переробка головної у Ф3 нічого не ламає.
- **Контентні пріоритети:** 1) індексація наявного; 2) хаби розділів; 3) особистий контент першої руки;
  4) `/services/` — переконливість для прямих відвідувачів, а не полювання на комерційні запити.
