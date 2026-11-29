# Кэш Claude Code: лимит тает после перерыва

Раздел: Агенты. Добавлен в базу: 2026-11-26.
Автор: Ilja Nevolin (замеры), плагин cache-band: privatekey7.

## Что делает

Claude Code держит копию чата час на подписке и 5 минут на API-ключе. Вернулся позже, и следующее сообщение пересобирает весь чат: в замере на чате 97 тыс. токенов это около 10× от нового чата. Лечится двумя командами, а мой плагин cache-band показывает под полем ввода, сколько ещё живёт кэш, и предупреждает за 5 минут.

## Команды и шаги

```
/compact Keep: the open issue, files touched, test command
/clear
Goal: …
Done: …
Next: …
/usage
/plugin install cache-band --marketplace privatekey7/cache-band
```

Первая: до перерыва. Вторая: если уже вернулся, новый чат и три строки, где остановился. /usage: строка Prompt cache (main). Четвёртая ставит капсулу кэша (scope user = во всех сессиях); в десктопе + → Plugins → Add marketplace → privatekey7/cache-band. /cache открывает подробности.

## Учти

10× измерено на API-ключе, для подписки автор замеров посчитал, но не замерил.

## Ссылки

- Источник: https://github.com/inevolin/claude-code-usage-analysis
- Ролик: https://youtube.com/shorts/pZZyHZLr-E8 (Ушёл на обед, вернулся в тот же чат, и одно короткое сообщение съело лимит как десять)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=claude-code-cache
- Эта страница: https://privatekey7.github.io/links/tools/claude-code-cache.md
