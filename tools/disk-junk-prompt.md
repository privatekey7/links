# Промпт: ИИ находит, чем забит диск, и сам ничего не удаляет

Раздел: Промпты. Добавлен в базу: 2026-11-30.
Автор: Рафаэл Фернандес (Rafael Fernandes Lopes); вариант с Mole от Ansub Khan.

## Что делает

Одна фраза в Claude или ChatGPT: найди, что можно удалить без вреда, составь список с размерами и ничего не удаляй, пока не попрошу. Доступ к папкам не даёшь, ИИ присылает команды только на чтение, ты запускаешь их сам и вставляешь вывод. Так автор вернул на Mac 94,5 ГБ.

## Команды и шаги

```
Мне нужно освободить место на компьютере (Windows). Найди файлы или папки, которые можно удалить без вреда (например, системные логи, кэш и папки node_modules), и составь их список с размером каждой (НИЧЕГО НЕ УДАЛЯЙ, ПОКА Я НЕ ПОПРОШУ). Доступ к папкам не проси. Дай мне команды PowerShell, которые только читают, я запущу их сам и пришлю вывод.
I need to free up space on my MacOS. Identify files or directories that can be deleted without harm (such as system logs, caches and node_modules directories) and make a list of them with the size of each one. Do not delete anything unless I ask.
Get-ChildItem $env:USERPROFILE -Directory -Force -ErrorAction SilentlyContinue | ForEach-Object { [pscustomobject]@{ GB = [math]::Round((Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 1); Folder = $_.FullName } } | Sort-Object GB -Descending | Select-Object -First 15
```

Первый промпт для Windows (приём автора с припиской про PowerShell), второй — промпт автора для Mac в его английском переводе. Третья — PowerShell без администратора: 15 самых больших папок в папке пользователя, только читает, идёт около 3 минут; вывод в чат, дальше вглубь — заменить $env:USERPROFILE на $env:LOCALAPPDATA. Удалять самому, по одному пункту, сперва спросив ИИ, что это за папка и вернётся ли она. Встроенное: Параметры → Система → Память → Рекомендации по очистке. У обычного ноутбука цифра будет скромнее, чем у разработчика. Не трогать документы, фото и папки, про которые ИИ не уверен.

## Учти

Mole (github.com/tw93/Mole, 76,5 тыс. звёзд) бесплатная чистилка для Mac и Windows, `mo clean --dry-run` сначала только показывает. Ставить только с GitHub, Homebrew, Scoop или mole.fit, копии на похожих сайтах не Mole. `mo clean` удаляет навсегда, мимо корзины.

## Ссылки

- Источник: https://rafaelf.dev/posts/free-mac-disk-space-with-ai
- Ролик: https://youtube.com/shorts/O8xr_9OMKxc (Парень освободил на забитом ноутбуке почти девяносто пять гигабайт, просто запретив нейросети удалять хоть один файл.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=disk-junk-prompt
- Эта страница: https://privatekey7.github.io/links/tools/disk-junk-prompt.md
