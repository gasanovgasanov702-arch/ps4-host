# PS4 11.50 — онлайн-хост для джейлбрейка (GoldHEN)

Публичный адрес: **https://gasanovgasanov702-arch.github.io/ps4-host/**

## Как пользоваться

1. Включи PS4 (прошивка 11.50) и подключи её к интернету.
2. Открой встроенный браузер и введи адрес выше.
3. Страница сама определит прошивку и запустит нужную цепочку (для 11.50 — lapse).
4. Дождись надписи об успехе и появления GoldHEN.

Ни ПК, ни флешка, ни кабель больше не нужны — всё отдаётся с GitHub Pages по HTTPS.

## Что внутри

- `index.html` — детект прошивки и выбор эксплойта
- `run_lapse.html` / `run_poops.html` — загрузчики цепочек
- `chain_lapse.js`, `chain_poops.js`, `core.js`, `mem.js`, `int64.js`, `ps4_offsets.js`, `rpc_worker.js`
- `payload.bin` — GoldHEN
- `patches/*.bin` — патчи под прошивки 11.00 / 11.50 / 12.00 / 12.50 / 13.00

Файлы в репозиторий не коммитятся: workflow `.github/workflows/pages.yml` скачивает их при каждой сборке и публикует как сайт.

## Обновление

Actions → *pages* → Run workflow.
