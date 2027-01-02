# go-updates — Открытая витрина обновлений серии go / Signed Update Feed

Публичный репозиторий подписанной Ed25519 ленты обновлений **goInstaller** и всех шести продуктов серии: **goVLESS pro**, **goTelegram pro**, **goDNS pro**, **goKaskad pro**, **goWARP pro**, **goAmnezia pro**.

*Public Ed25519-signed version and changelog showcase for goInstaller and the `go*` ecosystem. Contains zero proprietary source code and zero secrets — servers fetch updates over Raw CDN with 0 GitHub PAT quota.*

- **Ревизия ленты (Revision):** `22`
- **Опубликовано (Published UTC):** `2027-01-02T11:41:46Z`
- **Ключ подписи Ed25519 (`key_id`):** `a656b7b2f67d472c`
- **Публичный ключ (`GOINST_UPDATES_PUBKEY`):** `19302523a9a3b669c6d29675e1e7c9135c73f49990c2d6e8b14c84337986a08d`
- **Индекс и подпись:** [`v1/index.json`](v1/index.json) · [`v1/index.json.sig`](v1/index.json.sig)

## Актуальные версии / Latest Versions

| Продукт / Product | Ветка / Branch | Версия / Version | Коммит / Commit | Описание релиза / Release Notes | JSON |
|---|---|---|---|---|---|
| **goInstaller** | `main` | [`1.4.5`](v1/notes/goinstaller/1.4.5.md) | `ffacfaab` | [Что нового](v1/notes/goinstaller/1.4.5.md) | [`goinstaller.main.json`](v1/changelogs/goinstaller.main.json) |
| **goVLESS pro** | `main` | [`1.5.10`](v1/notes/govless/1.5.10.md) | `7e3709e3` | [Что нового](v1/notes/govless/1.5.10.md) | [`govless.main.json`](v1/changelogs/govless.main.json) |
| **goTelegram pro** | `main` | [`2.10.68`](v1/notes/gotelegram/2.10.68.md) | `5f2a6703` | [Что нового](v1/notes/gotelegram/2.10.68.md) | [`gotelegram.main.json`](v1/changelogs/gotelegram.main.json) |
| **goDNS pro** | `dev` | [`1.3.14`](v1/notes/godns/1.3.14.md) | `a044e6f3` | [Что нового](v1/notes/godns/1.3.14.md) | [`godns.dev.json`](v1/changelogs/godns.dev.json) |
| **goKaskad pro** | `main` | [`3.5.12`](v1/notes/gokaskad/3.5.12.md) | `cb3cfcca` | [Что нового](v1/notes/gokaskad/3.5.12.md) | [`gokaskad.main.json`](v1/changelogs/gokaskad.main.json) |
| **goWARP pro** | `main` | [`2.5.3`](v1/notes/gowarp/2.5.3.md) | `13a00777` | [Что нового](v1/notes/gowarp/2.5.3.md) | [`gowarp.main.json`](v1/changelogs/gowarp.main.json) |
| **goAmnezia pro** | `main` | [`1.0.18`](v1/notes/goamnezia/1.0.18.md) | `c35fae2b` | [Что нового](v1/notes/goamnezia/1.0.18.md) | [`goamnezia.main.json`](v1/changelogs/goamnezia.main.json) |

### Последние изменения / Latest Highlights

- **goInstaller** [`1.4.5`](v1/notes/goinstaller/1.4.5.md) (2027-01-02) — Кэш MCP и ветка main для goKaskad pro, идемпотентная двуязычная лента и ускоренный TUI/MOTD
- **goVLESS pro** [`1.5.10`](v1/notes/govless/1.5.10.md) (2027-01-02) — Telegram-бот (исправления и UX/UI)
- **goTelegram pro** [`2.10.68`](v1/notes/gotelegram/2.10.68.md) (2026-12-31) — systemd unit status not_installed fix, logbudget timer re-arm, teardown stop & reset-failed…
- **goDNS pro** [`1.3.14`](v1/notes/godns/1.3.14.md) (2026-12-31) — Таймер фильтров в полосе служб веб-панели
- **goKaskad pro** [`3.5.12`](v1/notes/gokaskad/3.5.12.md) (2027-01-02) — запасы памяти служб, точное определение OOM и коды ошибок
- **goWARP pro** [`2.5.3`](v1/notes/gowarp/2.5.3.md) (2026-12-30) — GOWARP_KEY env, curl config, safe os-release, port check, EOF cancel, gowarp-bot migration &…
- **goAmnezia pro** [`1.0.18`](v1/notes/goamnezia/1.0.18.md) (2026-12-31) — Таймер раньше службы, очистка reset-failed и goamnezia-isolation в здоровье панели

<details>
<summary>Все ветки (main / dev / test) / All Branches</summary>

| Продукт / Product | Ветка / Branch | Версия / Version | Коммит / Commit | Описание релиза / Release Notes | JSON |
|---|---|---|---|---|---|
| **goInstaller** | `main` | [`1.4.5`](v1/notes/goinstaller/1.4.5.md) | `ffacfaab` | [Что нового](v1/notes/goinstaller/1.4.5.md) | [`goinstaller.main.json`](v1/changelogs/goinstaller.main.json) |
| **goVLESS pro** | `main` | [`1.5.10`](v1/notes/govless/1.5.10.md) | `7e3709e3` | [Что нового](v1/notes/govless/1.5.10.md) | [`govless.main.json`](v1/changelogs/govless.main.json) |
| **goTelegram pro** | `main` | [`2.10.68`](v1/notes/gotelegram/2.10.68.md) | `5f2a6703` | [Что нового](v1/notes/gotelegram/2.10.68.md) | [`gotelegram.main.json`](v1/changelogs/gotelegram.main.json) |
| **goTelegram pro** | `dev` | [`2.10.68`](v1/notes/gotelegram/2.10.68.md) | `febaba65` | [Что нового](v1/notes/gotelegram/2.10.68.md) | [`gotelegram.dev.json`](v1/changelogs/gotelegram.dev.json) |
| **goDNS pro** | `main` | [`1.0.2`](v1/notes/godns/1.0.2.md) | `72f45c92` | [Что нового](v1/notes/godns/1.0.2.md) | [`godns.main.json`](v1/changelogs/godns.main.json) |
| **goDNS pro** | `dev` | [`1.3.14`](v1/notes/godns/1.3.14.md) | `a044e6f3` | [Что нового](v1/notes/godns/1.3.14.md) | [`godns.dev.json`](v1/changelogs/godns.dev.json) |
| **goKaskad pro** | `main` | [`3.5.12`](v1/notes/gokaskad/3.5.12.md) | `cb3cfcca` | [Что нового](v1/notes/gokaskad/3.5.12.md) | [`gokaskad.main.json`](v1/changelogs/gokaskad.main.json) |
| **goWARP pro** | `main` | [`2.5.3`](v1/notes/gowarp/2.5.3.md) | `13a00777` | [Что нового](v1/notes/gowarp/2.5.3.md) | [`gowarp.main.json`](v1/changelogs/gowarp.main.json) |
| **goAmnezia pro** | `main` | [`1.0.18`](v1/notes/goamnezia/1.0.18.md) | `c35fae2b` | [Что нового](v1/notes/goamnezia/1.0.18.md) | [`goamnezia.main.json`](v1/changelogs/goamnezia.main.json) |

</details>

## Шпаргалка CLI и проверка зеркал / CLI Cheat-Sheet & Mirrors

```bash
# Проверить список и подпись Ed25519 всех настроенных зеркал на сервере
goinstall --mirrors test

# Посмотреть «Что нового» и историю коммитов из терминала
goinstall --changelog

# Полная история релизов продукта (govless, gotelegram, godns, gokaskad, gowarp, goamnezia, @self)
goinstall --changelog <id> --history
```

### Зеркала ленты (`v1`) / Feed Endpoints

- Primary (GitHub Raw CDN): `https://raw.githubusercontent.com/anten-ka/go-updates/main/v1`
