# SvitloBar — графік відключень світла в рядку меню macOS

Застосунок для рядка меню macOS 13+ (Apple Silicon та Intel), що показує графік відключень електроенергії для 23 регіонів України. Публічний репозиторій: `git@github.com:dzuba1987/svitlo-bar.git`. Опис для користувачів лежить у `README.md`.

## Структура

- `Sources/main.swift` — увесь застосунок, один файл (~2900 рядків, AppKit + WKWebView, без SPM і Xcode-проєкту). Основні типи:
  - `AppDelegate` — рядок меню, меню з графіком, таймери оновлення.
  - `SettingsWindowController` — вікно налаштувань: місця, адреса, черга, «Мініграфік», датчик.
  - `ScheduleService` — вибирає джерело даних і переходить на запасне.
  - Клієнти: `SvitloPulseClient` (основне джерело), `GPVClient` (gpv-ua.com), `YasnoClient` (черга для Києва та Дніпропетровщини), `MirrorClient` (дзеркало vn-progr/gpv-voe-vinnytsia), `VOEClient` (сайт VOE через прихований WKWebView).
  - `Store` — налаштування в UserDefaults (domain `ua.vn.svitlobar`). `Region` — список операторів.
  - `ScheduleMath`, `DayBuilder`, `PowerLevel`, `PowerInterval` — 48 півгодинних слотів доби.
  - `TimelineBarView`, `DotView` — смуга графіка в меню. `GridFact` — факт від датчика мережі.
  - `Updater` — самооновлення з GitHub Releases кожні 6 годин.
- `Info.plist`, `AppIcon.icns`, `assets/` — ресурси. `tools/make-icon.swift` генерує іконку з `assets/icon.svg`.
- `VERSION` — базова версія (major.minor).

## Збірка та реліз

- `./build.sh` — universal-збірка (`swiftc` для arm64 і x86_64, потім `lipo`), ad-hoc `codesign`, `dist/SvitloBar.zip`, встановлення в `~/Applications/SvitloBar.app`. З `SKIP_INSTALL=1` лише збирає.
- `./release.sh "опис"` виконує `git add -A`, commit і push у `main`.
- **Кожен push у `main` автоматично публікує реліз** (`.github/workflows/release.yml`): версія підіймається на +1 від останнього тегу, а текст коміту стає описом релізу. Релізу не буде лише тоді, коли змінено тільки `README.md`, `.gitignore` чи `CLAUDE.md`. Пушити тільки на явну команду користувача.

## Дані VOE (Вінниця)

`disconnection.voe.com.ua` захищений WAF, тому curl отримує 403. Працює так: сторінка відкривається в WebView, з DOM береться `input[name=csrf]`, і зі сторінки виконується `POST /api/search.php`. Підказки адреси дає `/api/autocomplete.php?type=city|street|house`. Рівні в сегментах означають: 0 — світло є, 1–2 — можливе відключення, 3 і більше — точне відключення.

## Споріднені проєкти

- `../svitlo-android` — Android-віджет з тією ж логікою VOE.
- `../svitlo-ios-widget` — віджет для Scriptable на iOS.
