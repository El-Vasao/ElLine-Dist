# El Line — dist

Публичные сборки продукта **El Line** (прошивка ESP32-C3 и Android-пульт).

Исходники: [ElLine-EspUnit](https://github.com/El-Vasao/ElLine-EspUnit), [ElLine-Android](https://github.com/El-Vasao/ElLine-Android).  
Стенд: [ElLine-CarEmu](https://github.com/El-Vasao/ElLine-CarEmu).  
В этом репозитории в git **нет** бинарников — только [Releases](https://github.com/El-Vasao/ElLine-Dist/releases).

## Что скачивать

| Файл | Назначение |
|------|------------|
| `ElLine-remote-<ver>.apk` | Android-приложение (установка со стороны) |
| `ElLine-<ver>.bin` | Прошивка ESP32-C3 (полная заливка) |
| `ElLine-<ver>-ota.bin` | OTA-пакет SoftAP |
| `build-info.json` | Метаданные сборки прошивки (если приложено) |

Отладочные сборки (`*-debug.bin`) в публичные релизы **не** входят.

### Виды тегов

- **`bundle-<fw>+<app>`** — парный набор (прошивка + APK). Первый и согласованные полевые выкладки.
- **`fw-<ver>`** — только прошивка.
- **`app-<ver>`** — только APK.

Версии прошивки и приложения независимы (разные линии `VERSION`).

## SoftAP

После factory reset: точка `ElLine-Setup`, пароль по умолчанию `ThisIsMyCarrot`.  
Точка доступа считается доверенной; отдельной авторизации веб-интерфейса нет.

## Документация изделия

- Блок: [EspUnit README](https://github.com/El-Vasao/ElLine-EspUnit/blob/main/README.md)
- Пульт: [Android README](https://github.com/El-Vasao/ElLine-Android/blob/main/README.md)

MQTT proto **2**. Совместимость конкретной пары fw/app — в описании bundle-релиза.
