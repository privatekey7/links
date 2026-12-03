# deep-research от Google: глубокий ресёрч в Claude Code одним скиллом

Раздел: Скиллы. Добавлен в базу: 2026-12-02.
Автор: Google (Philipp Schmid, Google DeepMind).

## Что делает

Один файл с правилами превращает агента в исследователя: он делит вопрос на 3–5 частей, раздаёт их параллельным субагентам, берёт цифры только из первоисточников и пишет отчёт со ссылками и разделом «что не подтвердилось». В слепых сравнениях Google отчёты со скиллом выбирали больше чем в 90 % случаев (на Gemini 4 Neon).

## Команды и шаги

```
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab
/demolab:deep-research <вопрос>
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
npx skills add google-gemini/demolab --skill deep-research
```

Первые три: Claude Code (установка и запуск), дальше Codex и любой агент. Сам скилл почти не включается: зови его явно командой или словами «используй скилл deep-research». Для простых вопросов не нужен, только для широких тем и сравнений. Можно без плагина: файл в ~/.claude/skills/deep-research/SKILL.md.

## Учти

Экспериментальный, «not an officially supported Google product». Цифра 90 % от самой Google, замеры на Gemini 4 Neon; на Claude прирост не измерен. Отчёт выходит дольше (минуты) и длиннее.

## Ссылки

- Источник: https://github.com/google-gemini/demolab/tree/main/skills/deep-research
- Ролик: https://youtube.com/shorts/cvArOLoJdrs (Один короткий файл на пять правил победил в девяти слепых сравнениях из десяти против обычных ответов нейросети.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=google-deep-research-skill
- Эта страница: https://privatekey7.github.io/links/tools/google-deep-research-skill.md
