# Здача WS8

## Дані

- Роль: pm
- Команда: property-workflows
- GitHub-логін: solomchaak
- Ваше репо: https://github.com/solomchaak/property-workflows-spec
- SHA: f287b4160a281167acd17a251c86961c353f35f5
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: —

## PM

- Сховище вимог: issues
- Зріз 3: менеджер призначає підрядника (вендора) на задачу під час запуску шаблону, а підрядник бачить і виконує лише призначені йому задачі; доступ кожної ролі перевіряється й для прямих запитів.
- Вимоги зрізу 3 (A): https://github.com/solomchaak/property-workflows-spec/issues/39
- Відмовні AC і AC про стан інтерфейсу (A): вимога https://github.com/solomchaak/property-workflows-spec/issues/39 — AC-VENDOR-06 (чужі дані: чужий запуск за прямим посиланням), AC-VENDOR-07 (чужі дані: позначити чужу задачу напряму), AC-VENDOR-08 (заборонена роль: список шаблонів за прямим посиланням), AC-VENDOR-09 (заборонена роль: запуск шаблону напряму); стан — AC-VENDOR-10 (порожній список запусків)
- Самоперевірка за чеклістом (A): https://github.com/solomchaak/property-workflows-spec/issues/39#issuecomment-6517174839
- Roadmap і матриця прав для зрізу 3 (A): https://github.com/solomchaak/property-workflows-spec/issues/1#issuecomment-6517173717
- Як доводимо — AC зрізів 1–2 (C): https://github.com/solomchaak/property-workflows-spec/issues/1 (розділ «Як доводимо») і коментар https://github.com/solomchaak/property-workflows-spec/issues/1#issuecomment-6517173717
- Питання, на які ви відповіли (D): https://github.com/solomchaak/property-workflows-spec/issues/41, https://github.com/solomchaak/property-workflows-spec/issues/42, https://github.com/solomchaak/property-workflows-spec/issues/43, https://github.com/solomchaak/property-workflows-spec/issues/44, https://github.com/solomchaak/property-workflows-spec/issues/45, https://github.com/solomchaak/property-workflows-spec/issues/46, https://github.com/solomchaak/property-workflows-spec/issues/47, https://github.com/solomchaak/property-workflows-spec/issues/48, https://github.com/solomchaak/property-workflows-spec/issues/49, https://github.com/solomchaak/property-workflows-spec/issues/50
- Зміни вимог із журналом змін (D): https://github.com/solomchaak/property-workflows-spec/issues/39#issuecomment-6763513707 (AC-VENDOR-07, 08 змінено, AC-VENDOR-11…18 додано), https://github.com/solomchaak/property-workflows-spec/issues/3#issuecomment-6763514234 (AC-TASK-19, закрите Q1)

### Приймання за UAT (трек B)

- Таблиця приймання PM (B): заповнено: вкладка property-workflows, розробники @dmudryk, @OleksandrMartynov, @vhrytsyndyshynquitcode, @vsmrnk, @ylehenkyi-qc, @yuriivynar — по 3 AC кожного (18 рядків)
- Відхилення від вимог (B): відхилень немає
- Звірка «вердикт агента ↔ запис» і «AC ↔ специфікація» (B): «Тоді» у звітах дослівно збігається з AC у всіх 18 рядках; вердикти агентів збігаються із записами. Знайдено: @ylehenkyi-qc — кадри AC-DSYS-02 і AC-EDITOR-07 однакові (що це сторінка версій, видно лише з кроків тесту); @OleksandrMartynov AC-EDITOR-09 — декоративна картка на сторінці входу (оцінка 2), перевірено повторно 28.11 у браузері: картки немає — 3; @vhrytsyndyshynquitcode AC-EDITOR-19 — у списку залишок тестового шаблону «1» (поза «Тоді»). У браузері 28.11 перевірено рядки @yuriivynar (EDITOR-07, 09, 19), @dmudryk (DSYS-02), @OleksandrMartynov (EDITOR-07, 09); проди @vhrytsyndyshynquitcode і @ylehenkyi-qc 28.11 відповідали `"db":"down"` — їхні рядки прийнято за кадрами й тестами.
- Підпис у репо розробників (B): https://github.com/yuriivynar/property-workflows/pull/40#issuecomment-7240214808, https://github.com/dmudryk/property-workflows/pull/32#issuecomment-7240215251, https://github.com/OleksandrMartynov/property-workflows/pull/74#issuecomment-7240196533, https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/36#issuecomment-7240379081, https://github.com/ylehenkyi-qc/property-workflows/pull/41#issuecomment-7240379453, https://github.com/vsmrnk/property-workflows/pull/33#issuecomment-7240379864

## Розробник

—

## Бонус

10 golden cases для майбутньої AI-функції: https://github.com/solomchaak/property-workflows-spec/issues/40
