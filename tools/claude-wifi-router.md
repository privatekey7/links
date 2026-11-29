# Claude Code чинит домашний Wi-Fi

Раздел: Промпты. Добавлен в базу: 2026-11-28.
Автор: Maverick Maltin.

## Что делает

Claude Code на компьютере в домашней сети меряет скорость, смотрит канал и соседские сети, правит настройки роутера с твоего разрешения, потом показывает все устройства в Wi-Fi и отмечает незнакомые.

## Команды и шаги

```
Do these in order and show each one under its own short heading:
1) Connect to my router and find everything that's slowing my Wi-Fi down.
2) Show me every fix you found, then make the ones I say yes to and run the speed test again.
3) Now show me every device connected to my Wi-Fi and flag anything you don't recognize.
4) Tell me what each one of these devices actually is and flag anything you can't identify.
5) Block anything I confirm isn't mine and secure my network for good so no one can hack into it.

Before you change anything, back up my router settings and ask me first. When you need my router password, open the router's login page and let me type it in myself.
Something stopped working after your changes. Put my router and my computer back the way they were, using the backup you saved.
Check why my Wi-Fi is slow. Read-only commands only. Change nothing.
```

Приложение Claude на компьютере → Code → Local, папка WiFi на рабочем столе. Первое: основной промпт, второе: откат, третье: только посмотреть. Пароль роутера вводи на его странице, не в чат.

## Учти

Нужен платный Claude и компьютер в той же сети. Свой телефон с частным MAC может выглядеть как чужой. Выше тарифа провайдера скорость не вырастет.

## Ссылки

- Источник: https://mavgpt.ai/resources/claude-make-wifi-faster-see-who-is-on-it
- Ролик: https://youtube.com/shorts/hBMj2b0eZY4 (Домашний Wi-Fi тормозил два года, пока один запрос не разогнал его больше чем вдвое и не нашёл в сети чужие устройства)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=claude-wifi-router
- Эта страница: https://privatekey7.github.io/links/tools/claude-wifi-router.md
