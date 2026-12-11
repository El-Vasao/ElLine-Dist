# Как выпускать (персонал)

Бинарники только в GitHub Releases. Секрет `DIST_GITHUB_TOKEN` — в EspUnit и Android.

## Обычный путь

1. Прошивка: EspUnit Actions → **Release Dist (firmware)**, или тег `fw-<ver>`, или `python tools/publish_dist.py fw`.
2. APK: Android Actions → **Release Dist (app)**, или тег `app-<ver>`, или `python tools/publish_dist.py app`.

## Парный bundle

- **Первый релиз** и согласованные полевые выкладки: тег `bundle-<fw>+<app>` со всеми файлами.
- Dist Actions → **Bundle release** (после отдельных `fw-*` / `app-*`), либо EspUnit `python tools/publish_dist.py bundle --app <ver>`.
- **Не** запускать на каждый patch — только явно.

## SoftAP

`ElLine-Setup` / `ThisIsMyCarrot` после factory reset.
