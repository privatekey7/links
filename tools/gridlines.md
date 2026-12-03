# gridlines: скилл, который выравнивает интерфейс по линиям

Раздел: Дизайн. Добавлен в базу: 2026-12-02.
Автор: Pritam Paul (@pritamux), продуктовый дизайнер; правила из редизайна Linear (Карри Сааринен) и Apple HIG.

## Что делает

Интерфейс от агента выглядит дёшево, потому что иконки и подписи стоят на 2–4 пикселя мимо. Скилл чертит направляющие по сайдбару, панели или меню, находит каждый элемент мимо линии и правит отступы контейнера, пока всё не встанет в пределах 1 px.

## Команды и шаги

```
npx skills add pritamux/gridlines
/gridlines line up the settings sidebar
window.__gridlines()
```

Первая ставит скилл (или скопировать папку skills/gridlines/ в ~/.claude/skills/gridlines/). Вторая — запуск в Claude Code, ещё он срабатывает на «alignment pass». Третья без установки: вставить в консоль страницы содержимое probe.js (raw.githubusercontent.com/pritamux/gridlines/main/skills/gridlines/probe.js), затем вызвать. Для фонового аудита со снимком нужен Playwright с Chromium. Меряй на 1440 и 390 px и открой все меню и диалоги, иначе промахи в них не найдутся.

## Учти

Трогает только отступы: цвета, шрифты, высоты строк и размеры кнопок не меняет. MIT, версия от 22.11.2026.

## Ссылки

- Источник: https://github.com/pritamux/gridlines
- Ролик: https://youtube.com/shorts/omhwZOG1IIg (Сайты после нейросетей вечно выглядят криво на пару пикселей, но один скилл чинит это по красной линейке.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=gridlines
- Эта страница: https://privatekey7.github.io/links/tools/gridlines.md
