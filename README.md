# Яндекс Музыка · Downloader

**Русский** · [English](#english)

Небольшое десктопное приложение для Windows: вставьте ссылку на трек —
и оно покажет, есть ли композиция в Яндекс Музыке, а затем сохранит её
в выбранную папку с удобным именем файла.

Интерфейс стилизован под Яндекс Музыку: тёмная тема, жёлтый акцент,
плавные анимации, обложки и аккуратные карточки. Поддерживаются
**русский и английский** языки.

---

## Возможности

- Вставка ссылки на **трек**, **альбом** или **плейлист** — или обычный
  поиск по названию песни.
- Проверка наличия трека, показ обложки, исполнителей, альбома, года
  и длительности.
- Выдача поиска и списки треков альбома/плейлиста в удобной выпадающей
  панели — можно сразу выбрать нужную композицию.
- Скачивание с выбором **папки** и **имени файла**.
- Выбор качества: лучшее (FLAC), высокое (MP3 320) или экономное (MP3 192).
- Встраивание обложки и тегов (ID3/FLAC/MP4) через `mutagen`.
- История последних загрузок с быстрым открытием файла.
- Перетаскивание ссылки прямо в окно.
- Без аккаунта доступен **фрагмент 30 секунд** — он честно подписан
  в имени файла и в интерфейсе.
- Вход в Яндекс по коду устройства (пароль не нужен) или вставка
  OAuth-токена вручную.
- Переключение языка в настройках; выбранный язык запоминается.
- Если у аккаунта есть **Яндекс Плюс**, подсказки про подписку
  автоматически скрываются.

---

## Быстрый старт

### Установщик

Запустите `YandexMusicDownloader-Setup.exe`, выберите язык установки
(русский или английский) и следуйте подсказкам. Установка выполняется
для текущего пользователя и не требует прав администратора.

### Готовый `.exe`

Запустите `dist\YandexMusicDownloader.exe`. Установка не требуется.

### Из исходников

```powershell
python -m pip install -r requirements.txt
python app.py
```

Требуется Python 3.11+ (проверено на 3.14) и Windows 10/11.

---

## Как пользоваться

1. Скопируйте ссылку вида `https://music.yandex.ru/track/178529`
   или введите название песни.
2. Нажмите **Проверить**.
3. Если открылся список — выберите трек.
4. Укажите папку, имя файла и качество.
5. Нажмите **Скачать**.

Ссылки на альбомы и плейлисты тоже поддерживаются: приложение покажет
список треков, из которого можно выбрать любой.

---

## Аккаунт и качество

Яндекс Музыка отдаёт полные треки только авторизованным пользователям
с активной подпиской **Яндекс Плюс**. Приложение не обходит это правило:

- **Без входа** — сохраняется фрагмент 30 секунд (MP3). Это явно видно
  в интерфейсе и в названии файла: `Исполнитель - Трек (фрагмент).mp3`.
- **С Яндекс Плюс** — после входа доступны полные треки в выбранном
  качестве.

Вход выполняется по коду: приложение открывает `ya.ru/device`, вы
подтверждаете вход, и токен сохраняется локально. Также можно вставить
готовый OAuth-токен в настройках.

---

## Язык интерфейса

Язык выбирается в **Настройках** или при установке. Он сохраняется в
`config.json` и применяется при следующем запуске. Быстрая проверка:

```powershell
python app.py --lang en
python app.py --lang ru
```

---

## Где хранятся настройки

`%APPDATA%\YandexMusicDownloader\config.json`

Там лежат токен, папка загрузок, история, язык и геометрия окна.
Файл никуда не отправляется. Удалите его, чтобы сбросить настройки.

---

## Сборка

### `.exe`

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Скрипт использует PyInstaller (`--onefile --windowed`), встраивает иконку,
шрифты, ресурсы и скрытый импорт `Crypto.Cipher.AES`.
Результат: `dist\YandexMusicDownloader.exe`.

Проверка собранного файла:

```powershell
.\dist\YandexMusicDownloader.exe --selftest
```

### Установщик

Нужен [Inno Setup 6](https://jrsoftware.org/isinfo.php) (команда `iscc`).

```powershell
iscc installer.iss
```

Результат: `installer\YandexMusicDownloader-Setup.exe`.
Установщик содержит выбор языка, ярлыки и запись выбранного языка в
реестр для первого запуска приложения.

---

## Технологии

- Python 3, PyQt6 — интерфейс и асинхронные обложки;
- неофициальный API `api.music.yandex.net`;
- `requests` — сетевые запросы;
- `mutagen` — теги и обложки;
- `pycryptodome` — расшифровка аудиопотока при необходимости;
- PyInstaller — сборка в один `.exe`;
- Inno Setup — установщик.

---

## Важно

Проект **неофициальный** и не связан с Яндексом. Названия, обложки
и аудио принадлежат их правообладателям.

Используйте приложение только для личного прослушивания и скачивания
того контента, на который у вас есть право. Соблюдайте условия сервиса
Яндекс Музыки и законодательство вашей страны. Автор не несёт
ответственности за использование программы.

### Про предупреждение SmartScreen

Лицензия MIT делает проект открытым, но **не убирает** предупреждение
Windows SmartScreen: для этого нужна подпись кода сертификатом
(обычно EV). Без сертификата при первом запуске Windows может показать
«Неизвестный издатель» — это ожидаемо. Нажмите «Подробнее» → «Выполнить
в любом случае», если скачали файл из этого репозитория.

---

## Лицензия

[MIT](LICENSE).

---

# English

A small Windows desktop app: paste a track link and it checks whether the
song exists in Yandex Music, then saves it to the folder you choose with a
clean file name.

The interface follows Yandex Music: dark theme, yellow accent, smooth
animations, artwork and tidy cards. **Russian and English** are supported.

## Features

- Paste a **track**, **album** or **playlist** link — or search by song title.
- Check availability and show artwork, artists, album, year and duration.
- Search results and album/playlist tracks in a dropdown panel.
- Choose the **folder** and **file name** before downloading.
- Quality selection: best (FLAC), high (MP3 320), data saver (MP3 192).
- Artwork and tags embedded via `mutagen` (ID3/FLAC/MP4).
- Recent downloads with one-click open.
- Drag a link straight into the window.
- Without an account a **30-second preview** is saved and clearly labelled.
- Sign in with a device code (no password) or paste an OAuth token.
- Language switch in Settings, remembered between launches.
- Plus-only prompts are hidden automatically when the account has
  **Yandex Plus**.

## Quick start

Run `YandexMusicDownloader-Setup.exe` and pick the installer language, or
run `dist\YandexMusicDownloader.exe` directly. To run from source:

```powershell
python -m pip install -r requirements.txt
python app.py
```

Python 3.11+ (tested on 3.14) and Windows 10/11 are required.

## Notes

Settings live in `%APPDATA%\YandexMusicDownloader\config.json` and never
leave the computer. The app is unofficial and not affiliated with Yandex.
Only download content you have the right to use.

MIT licensed. SmartScreen warnings cannot be removed without a real code
signing certificate; the MIT license alone does not change that.
