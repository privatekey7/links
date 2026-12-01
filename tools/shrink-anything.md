# shrink-anything: удалить мёртвый код, файлы и зависимости, не сломав тесты

Раздел: Агенты. Добавлен в базу: 2026-12-01.
Автор: EL4CTEO (бывший разработчик Roblox, автор fast-anything).

## Что делает

Находит мёртвый код, неиспользуемые файлы, зависимости и картинки, удаляет их и после каждого выреза гоняет твои же тесты: что прошло, остаётся, что сломало, возвращается. Всё обратимо. Меньше кода, меньше читать агенту: на демо-проекте на 46 % меньше токенов.

## Команды и шаги

```
npm i -g @el4cteo/shrink-anything
shrink-anything scan
shrink-anything go --agent claude -- npm test
shrink-anything undo --all
/plugin marketplace add EL4CTEO/shrink-anything
/plugin install shrink-anything@shrink-anything
/shrink-anything:shrink npm test
```

scan только показывает, ничего не меняет. go режет и отдаёт спорные места Claude (вместо npm test подойдёт pytest, cargo test, go test ./...). undo --all возвращает всё. Последние три — то же плагином в Claude Code. Без тестов это только скан, резать нельзя. Перед cut проверка должна проходить. На Windows (версия 0.1.1) cut -- npm test не находит npm, а обёртка через cmd /c проверку не запускает (issue #4): там пока только scan.

## Учти

46 % и «−45 % строк» — на демо-проекте с подложенным мусором, на живом проекте будет меньше. MIT, версия 0.1.1 от 25.11.2026.

## Ссылки

- Источник: https://github.com/EL4CTEO/shrink-anything
- Ролик: https://youtube.com/shorts/RmEwJoxCA2Y (Одна команда в терминале вырезает мёртвый код так, что нейросеть начинает тратить на сорок шесть процентов меньше токенов.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=shrink-anything
- Эта страница: https://privatekey7.github.io/links/tools/shrink-anything.md
