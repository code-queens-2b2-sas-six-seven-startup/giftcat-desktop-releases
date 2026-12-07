# GiftCat Desktop: загрузки

Здесь только установщики GiftCat Desktop и подписанный манифест обновлений.
Код приложения в этом репозитории не хранится.

**Последняя версия:** [Releases → Latest](../../releases/latest)

| Система | Файл |
|---|---|
| macOS, Apple Silicon (M1 и новее) | `GiftCat-<версия>-mac-arm64-ru.dmg` (или `-en.dmg`) |
| macOS, Intel | `GiftCat-<версия>-mac-x64-ru.dmg` (или `-en.dmg`) |
| Windows 10/11, большинство компьютеров | `GiftCat-<версия>-win-x64.exe` |
| Windows на ARM (Snapdragon) | `GiftCat-<версия>-win-arm64.exe` |

`-ru` и `-en` отличаются только языком подсказок в окне образа диска. SHA-256 каждого файла GitHub показывает в списке Assets релиза.

## macOS

1. Откройте `.dmg` и перетащите GiftCat в «Программы». Запускайте из «Программ».
2. При первом запуске macOS скажет, что приложение не удалось проверить: нажмите «Готово».
3. «Системные настройки» → «Конфиденциальность и безопасность» → внизу «Всё равно открыть», подтвердите.
4. Запустите GiftCat снова и нажмите «Открыть».

Не используйте `xattr -d com.apple.quarantine`: способ выше разрешает только это приложение.

## Windows

Запустите установщик. Если SmartScreen покажет «Система Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае». Права администратора не нужны.

## Обновления

GiftCat обновляется сам: новая версия скачивается в фоне, проверяется по подписи Ed25519 и ставится по кнопке «Обновить» в заголовке окна (или «Настройки» → «Обновления»).

---

# GiftCat Desktop downloads

Installers and the signed update manifest only. Download the latest version from [Releases](../../releases/latest). The app updates itself after the first install.
