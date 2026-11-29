# antialgorithm: ИИ без самого среднего ответа

Раздел: Скиллы. Добавлен в базу: 2026-11-26.
Автор: mankidev.

## Что делает

Для творческих задач: названия, слоганы, афиши, идеи. Модель сначала называет свой самый банальный вариант и уходит от него по причине из твоего проекта. Без скилла шесть афиш фестиваля вышли одинаковыми закатами, четыре названы Solstice; со скиллом все разные. Claude Code, Codex, Cursor, OpenCode.

## Команды и шаги

```
npx skills add mankidev/antialgorithm
/plugin install antialgorithm --marketplace mankidev/antialgorithm
Before you give a creative answer, find the obvious one first. Say it to yourself in one line: "the default here is X." Then do not use X unless the context truly asks for it.

Move away from the default by using what is specific to this case: the user's project, its world, its constraints, its audience, its odd details. A good choice could only belong here. A default choice could belong anywhere.

Do not swap one cliche for its well-known opposite. "Dark instead of bright" or "minimal instead of busy" is just the second most common answer.

Strange is not the goal. A choice that is odd but has no reason is as empty as a safe one. Each choice should have a reason you can say in one sentence, and the reason should come from this project, not from taste in general.
```

Первая: любой агент, вторая: плагин Claude Code. Третья: правило скилла, можно вставить в любой чат как инструкцию. Чем больше фактов о проекте в запросе, тем дальше от среднего уйдёт ответ.

## Учти

Нижний ряд примера автор отобрал примерно из 12 прогонов. Есть README на русском.

## Ссылки

- Источник: https://github.com/mankidev/antialgorithm
- Ролик: https://youtube.com/shorts/Jiq6s9_tl_k (Шесть раз просишь нарисовать афишу музыкального фестиваля, и шесть раз получаешь один и тот же фиолетовый закат)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=antialgorithm
- Эта страница: https://privatekey7.github.io/links/tools/antialgorithm.md
