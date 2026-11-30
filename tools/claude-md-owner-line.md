# Строка владельца для CLAUDE.md: Claude перестаёт плодить копии кода

Раздел: Промпты. Добавлен в базу: 2026-11-30.
Автор: Anthropic (гайд по Fable 5.2); проверка — Декс Хорти, SlopCodeBench, 27.11.2026.

## Что делает

Одна строка в CLAUDE.md говорит агенту, что код его. В тестах Anthropic модель сводила дубли в одну общую функцию в ~75 % прогонов вместо <10 %. У Декса Хорти скопированных строк стало почти ноль в 4 задачах из 6.

## Команды и шаги

```
You are the owner and long-term maintainer of this codebase, and its design is up to you.
/init
```

Первая: строка в CLAUDE.md в корне проекта (или ./.claude/CLAUDE.md), вставлять английский оригинал, его и мерили. /init в Claude Code создаст CLAUDE.md, если файла нет. Выходных токенов на 70–80 % больше, лимит уходит быстрее. Агент сам дописывает тесты и документацию, иногда меняет поведение: смотреть дифф, а не резюме.

## Учти

Для узких правок строку убрать: запрет «No drive-by refactors» её не отменяет. Цифры Anthropic на модели Fable 5.2 и маленьких задачах.

## Ссылки

- Источник: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#say-who-owns-the-code
- Ролик: https://youtube.com/shorts/kTG8DEPHffU (Четыреста пятьдесят скопированных строк кода сжались до семидесяти двух после одной строчки в правилах.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=claude-md-owner-line
- Эта страница: https://privatekey7.github.io/links/tools/claude-md-owner-line.md
