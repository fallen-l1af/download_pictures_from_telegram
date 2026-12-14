# download_pictures_from_telegram

Скрипт для скачивания картинок из Telegram-каналов с интерактивным выбором диапазона постов.

## Возможности

- Авторизация в Telegram по QR-коду.
- Выбор канала: `@username`, ссылка или номер из истории последних каналов.
- Проверка только нужного диапазона постов (отсчет с конца — от самых свежих).
- Запоминание уже проверенных постов, чтобы не скачивать их повторно.
- Прогресс-бар и итоговая статистика.

## Требования

- Python 3.10+ (используются аннотации вида `int | None`).
- Зависимости из `requirements.txt`.

## Установка

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Настройка

1. Получите `api_id` и `api_hash` на https://my.telegram.org (API development tools).
2. Скопируйте пример конфигурации и заполните его:

```bash
cp config.example.txt config.txt
```

3. Укажите свои значения в `config.txt`:

```
API_ID = 123456
API_HASH = "your_api_hash"
BASE_DOWNLOAD_DIR = "~/Downloads/Telegram/Pictures"
```

`config.txt` и файлы сессии `*.session` не попадают в git (см. `.gitignore`).

## Запуск

```bash
python3 download_pictures_from_telegram.py
```

При первом запуске откроется QR-код для входа в Telegram. Далее введите канал и
диапазон постов (отсчет с конца: `0` — самый свежий пост).

## Структура проекта

- `download_pictures_from_telegram.py` — точка входа, чтение конфигурации.
- `download_pictures_from_telegram_classes/MediaStorage.py` — папки, имена файлов, журнал проверенных постов.
- `download_pictures_from_telegram_classes/TelegramImageDownloader.py` — сессия Telegram, авторизация, скачивание.
- `download_pictures_from_telegram_classes/InteractiveCLI.py` — консольный диалог с пользователем.

## Безопасность

Не публикуйте `config.txt` и файлы `*.session` — они содержат доступ к вашему аккаунту Telegram.
