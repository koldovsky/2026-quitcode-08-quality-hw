# Здача WS8

## Дані

- Роль: dev
- Команда: property-workflows
- GitHub-логін: OleksandrMartynov
- Ваше репо: https://github.com/OleksandrMartynov/property-workflows
- SHA: 56724204d5c3c223ccf3967d14c6f10e645e5acd
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: https://property-workflows-rho.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://property-workflows-rho.vercel.app/api/health
- Зелений прогін `smoke` на `main`: https://github.com/OleksandrMartynov/property-workflows/actions/runs/41442495542
- `accounts.zip` на SHA: https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/accounts.zip
- Ролі тестових акаунтів: адміністратор — pm-admin@example.test, admin@example.test, admin.c@example.test; менеджер — pm-manager@example.test, manager.a@example.test, manager.b@example.test, manager.c@example.test, manager.d@example.test; підрядник — pm-vendor@example.test, vendor.v@example.test
- Версія `next`: next@16.4.3

### Шар якості для 3 AC

- 3 AC: AC-EDITOR-07 (відмова в браузері: заборонена роль), AC-EDITOR-09 (відмова в браузері: не увійшов), AC-DSYS-04 (стан інтерфейсу: порожній список запусків)
- QA proof pack: https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/docs/qa/proof-pack.md
- Ворота — PR із розбором знахідок (A): https://github.com/OleksandrMartynov/property-workflows/pull/48
- Ворота — зелений прогін `quality` на `main` (A): https://github.com/OleksandrMartynov/property-workflows/actions/runs/41442442657
- Ворота — обов'язкові перевірки в `solo-main` (A): «Ворота: fallow audit», «Покриття: доменна підлога» — додано 02.11.2026, після зеленого прогону `quality` на `main`; ruleset: https://github.com/OleksandrMartynov/property-workflows/rules/25405104
- Якість тестів — PR (B): https://github.com/OleksandrMartynov/property-workflows/pull/51
- Якість тестів — убитий мутант (B): `src/lib/supabase/public-paths.ts:7` `startsWith` → `endsWith` → AC-EDITOR-09 → https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/tests/auth/public-paths.test.ts#L24
- SQL-мутація (B): https://github.com/OleksandrMartynov/property-workflows/pull/51 — E7a, E7b (AC-EDITOR-07, `template_versions_select`) і P1 → KILLED
- UAT — специфікації (C): https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/tests/e2e/template-versions-forbidden.spec.ts, https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/tests/e2e/editor-visitor.spec.ts, https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/tests/e2e/runs-empty.spec.ts
- UAT — звіт на проді (C): https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/docs/qa/uat/2026-11-02/report.md
- UAT — PR зі звітом і відео (C): https://github.com/OleksandrMartynov/property-workflows/pull/74
- UAT — негативний контроль (C): https://github.com/OleksandrMartynov/property-workflows/pull/74 — NC-1 (навмисно хибне очікування в тесті) → FAIL (R1); NC-2 («Тоді» у вимозі змінено, тест і застосунок — ні) → NEEDS-HUMAN (R3: тест зелений, Haiku і Sonnet — FAIL)
- Рядки `docs/conformance.md` (C): AC-EDITOR-07 (реалізовано, UAT PASS) — https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/docs/conformance.md#L72, AC-EDITOR-09 (реалізовано, UAT PASS) — https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/docs/conformance.md#L74, AC-DSYS-04 (реалізовано, UAT PASS) — https://github.com/OleksandrMartynov/property-workflows/blob/56724204d5c3c223ccf3967d14c6f10e645e5acd/docs/conformance.md#L98
- Eval рецензента — PR з вадами, не злитий (D): https://github.com/OleksandrMartynov/property-workflows/pull/62
- Eval рецензента — таблиця й ключ (D): https://github.com/OleksandrMartynov/property-workflows/pull/62#issuecomment-6572058630
- Eval рецензента — правило й повторний прогін (D): правило https://github.com/OleksandrMartynov/property-workflows/commit/3191d27c8bb2ca53289dc4fed76fc4bafe5c5ae8 (PR #65), повторний прогін https://github.com/OleksandrMartynov/property-workflows/pull/62#issuecomment-6572536347
- Відхилення від PM (C): не надходило

## Бонус

UAT у CI: `.github/workflows/e2e.yml` (з матеріалів курсу) — ті самі `tests/e2e/*.spec.ts` на одноразовому Supabase в раннері, без хмарних секретів; зелений прогін через `workflow_dispatch` на `main`: https://github.com/OleksandrMartynov/property-workflows/actions/runs/41421999130 (звіт і записи — артефакт прогону). Що з цього випливає: перший прогін у CI (PR #63) упав на AC-EDITOR-09 і знайшов справжню ваду — hero сторінки входу показував назву й задачі шаблону «Tenant move-in» відвідувачу без входу; виправлено в #64 ще до прогону на проді, тепер `e2e` — на кожному PR і push у `main`.

## Після відгуку викладача (2026-11-29)

Стан нижче звірено з релізом [v1.0.1](https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.1): коміт `main` `808569f7215d494bcee931ce64f02e8f51a8f8a2`, він же на проді (`/api/health` повертає цей SHA, `"db":"ok"`, перевірено 2026-11-29). Посилання на файли ведуть на цей коміт.

| Порада з відгуку | Статус | Що зроблено / доказ |
|---|---|---|
| AC-EDITOR-07: у «Дано» перевірити, що в шаблону є версії 1 і 2 | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/76. У `ROLES` додано роль `admin` (лише читання): [auth.setup.ts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/auth.setup.ts#L28-L33). У «Дано» окремий контекст адміністратора бачить рядки «Version 1» і «Version 2»: [template-versions-forbidden.spec.ts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/template-versions-forbidden.spec.ts#L17-L31). Повторний UAT на проді 09.11 пройшов із цією передумовою (PASS): [звіт](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/uat/2026-11-09/report.md#L50-L60) |
| Довести другий рубіж за proxy в `requireViewer` | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/75. Тести [require-viewer.test.ts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/auth/require-viewer.test.ts#L56-L106) перевіряють чотири випадки: без сесії → `/login?next=…` (AC-EDITOR-09); без профілю, без ролі й з невідомою роллю → `/`; `requireAdmin()` не пускає менеджера. Stryker на `viewer.ts` дав 37 з 40 → 40 з 40: рядок «до → після» в [proof pack](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/proof-pack-ws8.md#L76) |
| Сид «Tenant move-in» не збігається з AC (3 і 2 задачі замість 2 і 3) | частково | https://github.com/OleksandrMartynov/property-workflows/pull/76. Міграцію не писали, бо застосовані міграції й версії не змінюються. Натомість є скрипт [`npm run template:ac`](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/scripts/tenant-move-in-to-ac.mjs#L1-L27): через функції редактора він зберігає нову версію у формі з AC і не робить нічого, якщо шаблон уже такий. У CI e2e запускає його двічі, другий раз перевіряє, що повтор нічого не змінює: [e2e.yml](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/.github/workflows/e2e.yml#L60-L64). UAT зрізу 3 бере задачі з поточної версії шаблону: [currentTemplateTasks](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/support/vendor.ts#L96-L115). Шаблон на проді ще не приведено до форми з AC |
| SQL-доказ записано на AC-EDITOR-07, а має бути на AC-EDITOR-29 | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/75. Тест бази тепер має назву «AC-EDITOR-29: прямим запитом менеджер B отримує лише поточну версію 2…»: [template-versions-db.test.ts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/db/template-versions-db.test.ts#L468-L475). Мутанти перейменовано на `E29a`/`E29b` з `ac: "AC-EDITOR-29"`: [mutants.mjs](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/scripts/mutants.mjs#L86-L100). У proof pack AC-EDITOR-07 доводять рендер сторінки й Stryker `canManageTemplates`: [рядки](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/qa/proof-pack-ws8.md#L82-L85) |
| AC-EDITOR-09: брати заборонені тексти з того самого джерела, що й `hero-copy.test.tsx` | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/76. Тест бере всі назви шаблонів, секцій і задач із сид-міграції, як і `hero-copy.test.tsx`: [editor-visitor.spec.ts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/editor-visitor.spec.ts#L10-L13), перевірка — [L41-L44](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/e2e/editor-visitor.spec.ts#L41-L44) |
| Додати `supabase/public-paths` у `FLOORED` | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/75. У `FLOORED` тепер `supabase/public-paths` і `supabase/viewer`: [vitest.coverage.config.mts](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/vitest.coverage.config.mts#L25-L26) |
| `forbidden.test.tsx` L48 не доводить AC | виправлено | https://github.com/OleksandrMartynov/property-workflows/pull/75. Тест лише компонента `Forbidden` перейменовано, AC ID у назві більше немає: [L48](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/templates/forbidden.test.tsx#L48). Доказ AC-EDITOR-07 — рендер справжньої сторінки: [L71-L78](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/tests/templates/forbidden.test.tsx#L71-L78) |
| Зробити `e2e` обов'язковим у ruleset, коли прогони стабільні | виправлено | `e2e` додано до обов'язкових перевірок ruleset [solo-main](https://github.com/OleksandrMartynov/property-workflows/rules/25405104) (2026-11-29). Шапка [e2e.yml](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/.github/workflows/e2e.yml) це фіксує, https://github.com/OleksandrMartynov/property-workflows/pull/134. `e2e` запускається на кожному PR без фільтра шляхів, тож жоден PR не застрягне без перевірки |

Ще не зроблено:

- **«Tenant move-in» на проді.** Треба один раз запустити `npm run template:ac` з ключами проду або в редакторі перенести «Order cleaning» у «Move-in day» і зберегти версію. Це зміна прод-даних від імені адміністратора, тож її робить власник репо.
