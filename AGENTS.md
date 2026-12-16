# AGENTS.md — parkinsandr.tech

> Спільні правила проєкту для всіх AI-агентів (Claude Code, Codex тощо) — **source of truth**.
> **Перед роботою прочитай `doc/STATE.md`** — що зараз у роботі, які проблеми відкриті, що заблоковано.
> `CLAUDE.md` лише імпортує цей файл і додає Claude-специфічне. Змінювати обидва — одним комітом.
> Позначки правил: `[enforced: <механізм>]` — порушення ловить тест/скрипт; `[advisory]` — перевіряється людиною/рев'ю.

## Контракт роботи

Стандарт — `~/Dashboard/prompts/repo_contract.md`; перевірка — `python3 -I ~/.claude/scripts/repo-contract-check.py --only oleksandr-site`.

- **Коміт:** `on-request` — лише на явне прохання власника («коміт»), лише свої шляхи: `git commit -- <шляхи>`, один логічний change — один коміт, `type(scope): summary`.
- **Пуш:** `on-command` — лише на «пуш» власника: `git push origin main` = прод-деплой (Vercel збирає `main` сам). Force-push, інші remote і гілки відхиляє шлюз (`.claude/remote-gate.json`).
- **Перевірка:** `npm test` (vitest) зелений до коміту; зміни CSP чи `vercel.json` — ще `npm run check:csp -- --local`, лід-форм — `npm run smoke:forms`; секрети ловить pre-commit (`.githooks/pre-commit` → `secret-scan.py`). Репо публічне — правило 9.
- **Рев'ю:** критерії рецензента — `REVIEW.md`; рівень (документи / дрібне / звичайне / критичне) — за `~/Dashboard/prompts/repo_contract.md`, розділ 3, не питати, а казати, який застосовано; критичне тут — `api/`, `lib/`, `db/*.sql`, розсилка (`announce`), `vercel.json` (CSP, редиректи). Codex `gpt-6.2-sol`; спірне вирішує доказ (тест, документація), не згода моделей; Gemini — лише дорадчо, рішення за Claude, незгоду — власнику.
- **Лише людина:** DNS і домен (реєстратор, Vercel → Domains), оплати й білінг (Vercel, Supabase, Resend, Upstash, Cloudflare), доступи до акаунтів (GSC, GA4, Clarity, Patreon, бот і канал Telegram), Cloudflare Worker заявок (код не в репо), листи й повідомлення людям, публікація текстів від імені власника.
- **Після «так»:** міграції в прод (`db/*.sql`, порядок — `db/README.md`), записи в прод-БД (`npm run register:post` без `--dry`), анонс (`npm run announce` без `--dry` — шле в Telegram-канал і листи підписникам), `scripts/indexnow.sh`, змінні й деплой Vercel, нова залежність.
- **Паралельні сесії:** worktree — `.worktrees/`; перед комітом `git diff --cached --name-only` і `git log --oneline -3` — чужий staged або свіжий чужий коміт: не комітити, сказати власнику; пуш штовхає й чужі незапушені коміти — казати про це.
- **Статті:** за `~/Dashboard/prompts/article_pipeline.md` — рівень за §2, артефакти в `doc/content/<slug>/`; `/article <тема>`. Рубрика Паркінсон — ще `doc/PARKINSON_EDITORIAL_POLICY.md` (правило 7).
- **SEO:** за `~/Dashboard/prompts/seo_standard.md` (GEO — «AI Readiness», Україна — «Україна: пошук і ШІ», YMYL — «Trust Signals Hierarchy») і `coding_specs.md`; у репо — лише винятки з посиланням на розділ стандарту (розділ «Schema і SEO/GEO» нижче); нових `FAQPage`/`HowTo` і `llms.txt` не додавати.

## Проєкт
Особистий сайт Олександра Кравченка — автора і розробника: щоденник, програмування, творчість (оповідання, музика,
кліпи), життя з хворобою Паркінсона. Розробка сайтів на замовлення — окремий комерційний хаб `/services/`.
З 2026-09-18 сайт переробляється з lead-generation сайту веб-розробника в особистий — `doc/PERSONAL_SITE_PLAN.md`.

- Static HTML без build step (Astro — фаза Ф6); хостинг Vercel (`vercel.json`); деплой = `git push` у `main`.
- Домен parkinsandr.tech; мова контенту — українська, код і конфіги — англійська; гео — Київська область.
- Аналітика: GA4 `G-Y891WWYE79`, Microsoft Clarity `w7i1iwx0ah`, Plausible (first-party проксі `/js/script.js` + `/api/event/`).
  GA4 — без рекламних cookie, персоналізації й Google Signals: `gtag("consent","default",…)` відмовляє `ad_storage`,
  `ad_user_data`, `ad_personalization` до `js`/`config` (реклами немає; Signals слав би пікселі на країнові домени
  Google, яких CSP не перелічить) `[enforced: tests/policy.test.js]`. Новий пост клонує сніпет разом із цим рядком.
  Конверсії Google Ads із лід-форм лишаються: без cookie й неперсоналізовані (`npa=1`), але з URL сторінки, referrer
  і User-Agent, на `pagead2.googlesyndication.com`. Прибрати й їх — відвʼязати Google Ads в адмінці GA4 і цей хост із CSP.
- Підписка: RSS (загальний + по розділах), публічний Telegram-канал `@parkinsandr` (`t.me/parkinsandr`,
  URL — константа `TELEGRAM_CHANNEL` у `scripts/link-policy.mjs`) і email через Resend
  (домен `send.parkinsandr.tech`, подвійне підтвердження, таблиця `subscribers`; форма — на 4 хабах).
- Vercel Functions: `api/comments.js`, `api/subscribe.js`, `api/subscribe/confirm.js`, `api/unsubscribe.js`,
  `api/tg-webhook.js`, `api/cron/{comments,subscribers}-retention.js` + `lib/` (Supabase через
  IPv4 transaction pooler, Upstash KV, Turnstile, Telegram). Чат на `/services/` (до Ф3 — на головній) — **скриптовий бот** (готові відповіді
  в JS, без LLM); заявки з бота й лід-форм пересилає в Telegram Cloudflare Worker `oleksandr-site.sashko1391.workers.dev`
  (код воркера не в репо).
- RSS: `scripts/build-feed.mjs` генерує загальносайтовий `public/feed.xml` і фіди розділів
  (`/parkinson/`, `/code/`, `/creative/`, `/journal/` — розділ із `HUB_MEMBERS`, до 30 найновіших у кожному).
  Тести: `npm test` (vitest).

## Плани й статус
| Документ | Статус |
|---|---|
| `doc/PERSONAL_SITE_PLAN.md` | 🟢 головний план переробки, фази Ф0–Ф7 |
| `doc/SERVICES_HUB_PLAN.md` | ✅ Ф1 виконано, у проді з 2026-09-19 (`/services/` із формою, перепривʼязка; фаза `f1-done`) |
| `doc/CONSISTENCY_PLAN.md` | ✅ Ф1.5 виконано 2026-09-20: чесні форми, одна модель цін, відгуки, цифри з джерелами |
| `doc/HUBS_PLAN.md` | ✅ Ф2 виконано 2026-09-21: хаби, архів `/blog/`, рамка рубрики, breadcrumbs → хаби (`f2-done`) |
| `doc/PARKINSON_EDITORIAL_POLICY.md` | ✅ затверджено 2026-09-21; текст у проді — `/parkinson/redaktsiina-polityka/` |
| `doc/PARKINSON_CLAIM_AUDIT.md` | ✅ аудит «твердження → джерело» 5 постів рубрики (Ф2, крок 2a) |
| `doc/SUBSCRIPTION_PLAN.md` | ✅ Ф4 виконано 2026-09-21: RSS по розділах, Telegram-канал, email із розсилкою |
| `doc/INDEXING_PLAN.md` | 🟢 трек «Індексація»: зроблене 2026-09-21, замір і виправлення 2026-10-07, наступний замір ~04.11 |
| `doc/baseline/` | 🔒 gitignored: сирі метрики baseline Ф0 |

Фази: Ф0 ✅ baseline · Ф1 ✅ `/services/` · Ф1.5 ✅ чесні форми й факти · Ф2 ✅ хаби `/code/`, `/creative/`,
`/parkinson/`, архів `/blog/`, рамка рубрики й breadcrumbs на хаби ·
Ф3 ✅ особиста головна + наскрізне меню · Ф4 ✅ підписка: RSS по розділах, Telegram-канал, email із розсилкою
(увесь ланцюжок перевірено живим прогоном 2026-09-21) · Ф5 продаж контенту (⛔ заблоковано) · Ф6 Astro ·
Ф7 членство (за попитом).
Паралельно: 🔴 **індексація — пріоритет №1**. Перед роботою над фазою — звір її статус у плані.

## Правила
1. **URL постів не переносимо.** Розділи — хаби поверх наявних URL; один пост = один self-canonical, може бути в кількох
   добірках. Перенесення — лише 1:1 через 301/308. `[advisory; биті внутрішні посилання ловить tests/links.test.js, редиректи vercel.json — tests/policy.test.js]`
2. **Комерційні сторінки не видаляємо** (`/services/*`, `/pricing/`, `/projects/*`, статті для замовників). `[advisory]`
3. **`@id` сутностей стабільні:** Person — `https://www.parkinsandr.tech/pro-mene/#author` (старий `/#author` заборонено);
   ProfessionalService — `https://www.parkinsandr.tech/#business` (не змінюється, навіть коли вузол переїде на `/services/`);
   `@id` клієнта `https://www.ladomyr.kiev.ua/#business` у кейсі Ладомир — не чіпати. Пошук/заміна в JSON-LD — лише за
   повним URL, не за суфіксом. `[enforced: tests/policy.test.js]`
4. **Не додавати `<link rel="preload" as="font">`** — на цьому сайті погіршує FCP/LCP (експеримент 2026-06-14).
   `[enforced: tests/policy.test.js]`
5. **Sitemap = рівно всі indexable сторінки; кожна HTML-сторінка, крім `404.html`, має рівно один
   rss-`alternate` на `/feed.xml` у `<head>`.** Сторінка розділу (хаб або пост, чий `primary`-хаб має фід)
   додає другий `alternate` — на фід свого розділу, і ставить його **першим**: клієнт, що розуміє лише один
   фід, має підписатися на тематичний. Склад визначає `tagsFor()` у `scripts/inject-rss.mjs`.
   `[enforced: tests/policy.test.js, tests/feed.test.js]`
6. **Фіди відповідають постам:** кожен фід — до 30 найновіших постів свого розділу (`MAX_ITEMS`),
   розділ береться з `HUB_MEMBERS`, загальний `/feed.xml` — з усіх постів. Після нового поста регенерувати;
   тест звіряє записані файли з тим, що згенерував би скрипт зараз. `[enforced: tests/feed.test.js]`
7. **Рубрика Паркінсон = «досвід пацієнта»** (рецензента-невролога немає): дисклеймер у видимій зоні, джерела,
   «перевірено: дата», журнал виправлень; завжди поза пейволом; без обіцянок лікування. `[advisory]`
8. **Одна велика зміна за раз;** перевірки після змін — функціональні (обсяги трафіку замалі для статистики). `[advisory]`
9. **Репо публічне:** у репо, комітах і PR — жодних сирих метрик, фінансових, юридичних чи особистих деталей; сирі
   дані — лише в gitignored `doc/baseline/`. `[advisory — перевір diff перед комітом]`
10. **Коміт і пуш — за «Контракт роботи»** вище. `[enforced: шлюз remote-write-gate для пушу]`
11. **Бекенд коментарів і скрипти змінюються разом із тестами;** `npm test` зелений до коміту.
    `[enforced: npm test — 30 файлів, 529 тестів: handlers, security, schema, feed, email, policy, links,
    internal-links, lead-forms, prices, testimonials, claims, faq-schema, images, hubs, nav, homepage,
    parkinson-frame, parkinson-claims, services-page, journal-index, repoint-anchors, announce, announce-email,
    subscribe, subscribe-ui, comments-ui, register-post, db-schema, csp-check]`
12. **Внутрішні посилання цілісні:** кожне same-origin посилання — `href`/`src`/`srcset`/`poster`/`xlink:href`, CSS
    `url()` у `<style>` і `style=""`, абсолютний `<meta content>` (`og:image`), URL у JSON-LD (крім `@id` сутностей;
    `item.@id` breadcrumbs — посилання) — веде на наявний файл у канонічній формі (www, https, зі слешем, без зайвого
    percent-encoding), фрагмент — на наявний `id` HTML-сторінки (зовнішні SVG-спрайти не підтримуються). URL-властивості
    JSON-LD — лише абсолютні; `id` на сторінці унікальні; `<base>` заборонено; кожна indexable сторінка має рівно один
    canonical = її URL. Політика фази (`scripts/link-policy.mjs`, `CURRENT_PHASE`; маніфест хабів Ф2 — `HUB_MEMBERS`): дозволені якорі головної, маніфест
    CTA, посилань на хаб і «напишіть мені» (за текстом посилання), breadcrumbs position 2, точна к-сть `@id #business`; покриття,
    повноту й цілі маніфесту тести перевіряють незалежно від нього; фазу перемикає коміт, що виконує міграцію.
    Не покрито: `<form action>` (API-маршрути — не файли). `[enforced: tests/links.test.js]`
13. **Підписка на email — згода й чесність:** лист розсилки завжди має видиме посилання на відписку
    і заголовки `List-Unsubscribe` + `List-Unsubscribe-Post` (one-click RFC 8058); доставка рахується
    по кожному отримувачу (`announcement_deliveries`), а не по посту, і повтор прогону не шле другий лист. подвійне підтвердження (GET лише показує кнопку, підтверджує
    тільки POST — інакше поштовий сканер «підтверджує» за людину); токени в БД лише як sha256; токен відписки
    ніколи не обнуляється; `/api/unsubscribe` свідомо БЕЗ same-origin-перевірки (one-click RFC 8058 приходить
    без `Origin`; авторизує сам токен); відповідь `/api/subscribe` однакова для нової й уже підписаної адреси,
    але ніколи не обіцяє листа, якого не надіслали (відмова Resend → 503). Ліміти на адресу — і в KV, і в БД.
    `[enforced: tests/subscribe.test.js, tests/subscribe-ui.test.js]`
14. **Правдивість:** сайт не видає скриптового бота за AI чи людину, власний продукт — за клієнта; без анонімних
    чи неперевірених відгуків; кожна цифра на комерційних сторінках — із кейсу або `/pricing/` (розбіжності між
    сторінками не множити, а виправляти в джерелі). Джерело правди для цін — `/pricing/` (модель B, рішення
    власника 2026-09-20): ціна кожної категорії й термін лендингу 5–7 днів беруться звідти, включно з JSON-LD
    і meta description; ринкові цифри (не мої ціни) — лише з поіменованим винятком у тесті. Відгук — одне
    формулювання на всіх сторінках, автор названий.
    Кожен відсоток на комерційній сторінці — або з посиланням на дослідження в тому ж абзаці, або своє
    вимірювання зі сторінкою, де воно показане, або умова роботи з маніфесту `tests/claims.test.js`.
    FAQPage-схема дослівно повторює видимий FAQ; заявлені `width`/`height` = пропорція самого файлу.
    `[enforced: tests/prices.test.js, tests/testimonials.test.js, tests/claims.test.js, tests/faq-schema.test.js,
    tests/images.test.js; /services/ — tests/services-page.test.js]`

## Чек-лист нового поста
1. Клон наявного поста того ж розділу (inline CSS, шрифти, аналітика). Title < 60, description < 155, canonical, OG/Twitter.
2. JSON-LD: Article (author → `/pro-mene/#author`) + BreadcrumbList; нових FAQPage не додавати (розділ «Schema і SEO/GEO»).
3. Коментарі: блок перед `</article>` (`inject-comments.mjs`) **+ `npm run register:post -- <розділ/slug>`**,
   інакше API 404. Скрипт не залежить від MCP-конектора: бере `DATABASE_URL` з `.env` і спершу перевіряє, що сторінка існує.
   `[advisory — перевір GET /api/comments?slug=… → 200]`
4. `sitemap.xml` (lastmod), пост у `HUB_MEMBERS` (`scripts/link-policy.mjs`) — інакше він не потрапить ні на хаб,
   ні у фід розділу, `node scripts/build-feed.mjs && node scripts/inject-rss.mjs`, картка в індексі розділу.
   Далі анонс: `npm run announce -- <розділ/slug> --dry` → перевірити текст → без `--dry`.
   `[enforced: tests/policy.test.js + tests/feed.test.js]`
5. Щонайменше 3 вхідні внутрішні посилання; після деплою — IndexNow + GSC «Запросити індексування». `[advisory]`

## Конвенції
- HTML: `public/{section}/{slug}/index.html`; зображення: `public/images/` WebP (основний) + JPG (fallback), описовий `alt`.
- JSON-LD inline у `<script type="application/ld+json">`; CSS inline у `<style>`.
- Title < 60 символів, патерн «{Тема} | Олександр Кравченко»; meta description < 155, ключ на початку.
- Шрифти self-hosted: Playfair Display (заголовки), Manrope (текст), JetBrains Mono (теги), усі з кирилицею, inline
  `@font-face`, `font-display: swap`.
- Бренд-кольори: `#1B3A5C` (blue-deep), `#5BA4D9` (blue-sky), `#F5F0EA` (milk).
- Коміти: `type(scope): summary`, один логічний change на коміт.

## Технічні нотатки
- Зовнішні скрипти: GA4, Clarity, Plausible (проксі), Turnstile (коментарі й підписка), `/js/comments.v2.js`.
- `vercel.json`: `redirects` — перенесені URL (1:1, `permanent`; ціль мусить існувати, старий файл — зникнути);
  `trailingSlash: true` + `cleanUrls: true` (неканонічні URL → 308 на форму зі слешем, без дублів
  для сканування). **Наслідок:** виклики API теж треба робити зі слешем (`/api/subscribe/`), інакше кожен
  запит коштує зайвий 308, а one-click POST від поштового клієнта може за ним і не піти. Те саме з `source`
  кожного rewrite під `/api/*`: 308 спрацьовує раніше за rewrites, тож безслешевий source не матчиться ніколи
  (проксі Plausible мовчав так 21.09–12.10.2026) `[enforced: tests/policy.test.js]`.
  rewrites Plausible; immutable-кеш `/fonts/*` і кожного `/js/<name>.vN.js` (правило на файл); headers `/feed.xml` і `/:section/feed.xml`;
  **перше** правило `headers` — security-заголовки на все, крім `/api/` (CSP блокує з 2026-10-12; перед зміною політики —
  `npm run check:csp -- --local`, після деплою — `npm run check:csp`); сторінки з токеном у функціях ставлять свій суворіший CSP `[enforced: tests/policy.test.js]`;
  crons: очистка коментарів (3:00) і підписників (3:30).
- Коментарі: `lib/db.js` — `prepare:false`, `ssl:'require'`, `max:1`; `DATABASE_URL` — лише IPv4 transaction pooler;
  зміна env у Vercel потребує редеплою.
- Postgres (Supabase, ЄС): `posts`, `comments`, `subscribers`, `announcement_deliveries`; міграції — `db/*.sql`
  (джерело правди схеми; порядок і статуси — `db/README.md`). RLS увімкнено на всіх таблицях; політики — лише
  anon-SELECT на `posts` і схвалені `comments` (страховка від витоку anon-ключа). Функції ходять через пулер
  роллю `postgres` (власник таблиць, `BYPASSRLS`), тож RLS на них не діє, а авторизація — у коді функцій.
- **Зовнішні залежності можуть тихо померти.** 2026-09-21 виявилося, що безкоштовне сховище Upstash KV зникло —
  і форма коментарів не приймала коментарі **з 11 серпня**, бо лічильники недоступні → fail-closed 503. Перевіряти
  час від часу: `POST /api/comments/` і `POST /api/subscribe/` із завідомо невалідною капчею мають віддавати **400**;
  503 або зависання = KV чи база.
- **Зміна пароля бази або секрету — це два місця.** `DATABASE_URL` живе у Vercel env, і після зміни пароля в Supabase
  потрібен редеплой, інакше функції висять на підключенні (у логах статус 0 / 504). `EMAIL_HASH_SECRET` замінювати
  не можна безболісно: від нього залежать хеш адреси (suppression) і токени відписки у вже надісланих листах.
- **Домен:** `parkinsandr.tech` → `www` — постійний **308**, налаштовано у Vercel → Domains (не в коді; до
  2026-10-07 був тимчасовий 307). Перевірка: `curl -sI https://parkinsandr.tech/` → `308`.
- Лаб-PSI цього сайту шумить (cold Vercel edge) — мірити 3–4 прогони, дивитись на медіану.

## Schema і SEO/GEO
Правила — `~/Dashboard/prompts/seo_standard.md`: типи schema — лише з галереї Google і для видимого контенту (SEO Guardrails,
п. 5); GEO — «AI Readiness»; боти ШІ й вимірювання — «AI-поверхні»; Україна — «Україна: пошук і ШІ»; YMYL — «Trust Signals
Hierarchy». Тут — лише винятки сайту (переглянуто 2026-12-16) `[advisory]`:

| Тип сторінки | Schema |
|---|---|
| Головна | Person, WebSite, WebPage |
| Хаб розділу | CollectionPage, ItemList, BreadcrumbList |
| `/services/` | CollectionPage, ItemList(Service), BreadcrumbList, ProfessionalService (вузол тут із Ф3) |
| Пост журналу / блогу | Article, BreadcrumbList; пісня чи кліп — ще MusicRecording або VideoObject |
| Кейс | Article, BreadcrumbList; опційно SoftwareApplication, LocalBusiness клієнта |
| Сервісний лендинг | Service, BreadcrumbList |
| Паркінсон (YMYL) | Article + видимий дисклеймер, джерела, дата перевірки |

- Наявні вузли поза галереєю Google (Person, WebPage, CollectionPage, Service, MusicRecording) — опис сутностей через `@id`
  (правило 3), лишаються; нові типи — лише з галереї.
- `FAQPage`: наявні на `/services/`, лендингах і постах лишаються, доки текст = видимий FAQ (`tests/faq-schema.test.js`,
  `tests/services-page.test.js`); нових не додавати. `HowTo` не використовувати; `llms.txt` не потрібен.
- robots.txt пускає пошукових ботів ШІ — не блокувати. Лише правдиві дані; `dateModified` — коли контент реально змінився;
  Rich Results Test після змін schema.
- YMYL (Паркінсон): джерела → видимий дисклеймер → прозорість методу → зовнішні авторитетні джерела; «не замінює лікаря».
- Метрики: індексація (Coverage) і к-сть URL з ≥ 1 показом; кліки й покази по розділах; події GA4 (`generate_lead`,
  `contact_click`, `chat_start`, `cta_click`).

## Довідник — `doc/AGENTS_REFERENCE.md`
Структура `public/` і папок коду, усі скрипти з прапорцями (`announce`, `register:post`, `check:links`, `check:csp`,
`smoke:forms`, `repoint-anchors`, IndexNow, Patreon), стан SEO на 2026-10. Читати перед роботою зі скриптами, структурою
сайту чи індексацією.

## Для агентів-рев'юерів
- За замовчуванням — **лише читання**; файли не змінювати без прямого прохання.
- Твердження планів звіряти з кодом (перераховувати самостійно), а не приймати на слово.
- Findings: severity (High/Medium/Low) + `файл:рядок` + суть + конкретний фікс, від найважчого. Якщо чисто — сказати прямо.

## Документація (`doc/`)
| Файли | Статус |
|---|---|
| `PERSONAL_SITE_PLAN.md`, `SERVICES_HUB_PLAN.md`, `CONSISTENCY_PLAN.md`, `HUBS_PLAN.md`, `PARKINSON_EDITORIAL_POLICY.md`, `SUBSCRIPTION_PLAN.md` | див. «Плани й статус» |
| `STATE.md` | 🟢 зріз моменту — **читати перед роботою**; оновлюється повним перезаписом |
| `BACKLOG.md` | 🟢 що попереду; виконане звідси видаляється й іде в `DEVELOPMENT_LOG.md` із датою |
| `DEVELOPMENT_LOG.md` | журнал (лише дописувати, ≤10 записів; старіші — `archive/DEVELOPMENT_LOG-2026.md`) |
| `PROJECT_CONTEXT.md` | довідник без хронології: ідентифікатори, env, шаблони сторінок, патерни |
| `COMMENTS_PLAN.md`, `AUDIT_FIXES_PLAN.md`, `AUTHOR_PAGE_PLAN.md`, `GETTING_CITED_ARTICLE_PLAN.md`, `TEPLIY_DVIR_CASE_PLAN.md`, `QUICKFIXES_PLAN.md`, `HOMEPAGE_B_PLAN.md`, `reviews/hub-spoke-changes.md` | ✅ виконані (історія) |
| `SEO.md`, `PARKINSANDR_TECH_12_WEEK_ACTION_PLAN.md`, `SEED_KEYWORDS.md`, `seed-keywords-intent-map.md` | 🗄 історичні: комерційна SEO-стратегія квітня 2026 |
| `AGENTS_REFERENCE.md` | 🟢 довідник агентів: структура, скрипти, стан SEO 2026-10 (винесено з `AGENTS.md`) |
| `leads.csv` | шаблон обліку заявок |
| `INDEXING_PLAN.md` | 🟢 трек індексації: зроблене 21.09, замір GSC і виправлення 07.10.2026, що міряти далі |
| `baseline/`, `research/`, `prompts/`, `overviews/`, частина `abaic_council/` | gitignored робочі матеріали |

## Зовнішні стандарти
- `~/Dashboard/knowledge/` — джерело правди для SEO/GEO/coding-політик
- `~/Dashboard/prompts/coding_standards.md`, `coding_specs.md` (PAGE_STANDARD_2026; Next.js-правила до static не застосовні), `seo_standard.md`
