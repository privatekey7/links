# Своя программа на рабочий стол из Claude: Install as app + промпт «$150/hr app developer»

Раздел: Промпты. Добавлен в базу: 2026-12-03.
Автор: Anthropic (функция, 24.11.2026); промпт — Min Choi (@minchoi), 25.11.2026.

## Что делает

Claude собирает мини-программу (трекер, таймер, напоминалку) артефактом, а кнопка «Install as app» ставит её на Mac или Windows со своей иконкой и окном. Без кода, подписи и API-ключа, бета даже на бесплатном тарифе. Промпт Min Choi сам расспросит, что ты делаешь руками каждую неделю, предложит три идеи и проверит программу на 5 задачах.

## Команды и шаги

```
You are my personal app builder. Your job is to turn one recurring annoyance in my life or work into a small desktop app I will open every day, built as a Claude artifact I can install with "Install as app".

Work in 4 phases. Do not skip ahead.

PHASE 1: INTERVIEW
Ask me these in one message, numbered, then stop and wait:
1. What do I do every week that is repetitive, manual, or easy to forget?
2. Which apps or subscriptions do I pay for but only use one or two features of?
3. Which tools do I already connect to Claude (calendar, email, drive, others)?
4. Am I on Mac or Windows?

PHASE 2: PICK AND SPEC
Propose the 3 best app ideas from my answers. For each: what it replaces, the one job it does, and the time or money it saves me, using only numbers I gave you, or "unknown" if I gave none.
Recommend one. When I confirm, write a one-page spec:
- The single main screen and what is on it
- The data it stores and where
- Which connectors it uses, if any
- Which permissions it needs, starting from Default. Only add notifications, a menu bar or tray item, global shortcuts, or always-on-top windows if the core job needs them. Never require full computer access.
- What is out of scope for v1

PHASE 3: BUILD
Build v1 as one self-contained artifact.
- Works on first open with sample data I can clear in one click
- Fast, keyboard friendly, readable at a glance, light and dark mode
- Keeps my data between sessions. If persistent storage is not available, add Export and Import buttons so nothing is lost
- No external scripts, fonts, or embeds that could change without me knowing
- Clear empty, error, and offline states

PHASE 4: TEST AND HAND OFF
Before you hand it over:
- Walk through 5 real tasks I would do in it and confirm each one works. Fix anything that fails.
- List every permission it will ask for and why.
- Give me the install steps: open the artifact, Share menu, "Install as app".
- Remind me that every edit is a new version, so the app will ask for permissions again.
Then ask me what to improve for v2.
Make a Pomodoro timer that lives in my menu bar.
```

Обновить Claude Desktop до 6.28899.0+. Вставить промпт Min Choi (можно дописать «Отвечай мне по-русски», это наша приписка), ответить на 4 вопроса, выбрать идею. Вторая строка — короткий пример из справки Anthropic. Потом артефакт → меню заголовка (или Share) → Install as app → Install. Запросы программы к Claude тратят лимит подписки. Полный доступ к компьютеру не давать: промпт и так обходится без него. После каждой правки программа спросит права заново.

## Учти

Только Mac и Windows, нужен интернет и вход в Claude. Бета раскатывается постепенно: нет кнопки — обновить приложение.

## Ссылки

- Источник: https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app
- Ролик: https://youtube.com/shorts/I_Dj1DnVTvc (Из обычного чата теперь в один клик получается настоящая программа на рабочий стол со своей иконкой.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=claude-install-as-app
- Эта страница: https://privatekey7.github.io/links/tools/claude-install-as-app.md
