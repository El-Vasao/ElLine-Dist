# Changelog

Пользовательские изменения публичных сборок El Line.  
Формат близок к [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/). Версии: `bundle-<fw>+<app>`, либо отдельные `fw-*` / `app-*`.

## [bundle-1.1.38+1.0.20] — 2026-12-11

Первый публичный парный релиз.

### Прошивка 1.1.38

- MQTT proto 2: pull телеметрии с `tip`, бюджет CIP на SIM800, reclaim после PUBACK.
- SoftAP по умолчанию после factory reset: `ElLine-Setup` / `ThisIsMyCarrot`.

### Приложение 1.0.20

- Догон графиков по `after` / `tip`, drain пакетов `/telemetry`, обрезка «будущего» хвоста при сдвиге часов.
- Окно статистики якорится на время устройства (`time.synced`).

[bundle-1.1.38+1.0.20]: https://github.com/El-Vasao/ElLine-Dist/releases/tag/bundle-1.1.38%2B1.0.20
