# mobile-agent-testers: 20 ИИ-тестеров на телефонах

Раздел: Агенты. Добавлен в базу: 2026-11-27.
Автор: Pierre Raffalli.

## Что делает

Каждый тестер: агент Claude Code на своём эмуляторе Android или симуляторе iOS с персоной (телефон, язык, размер шрифта). Пользуется приложением как новичок и пишет баг-репорты со скриншотами. На LocalSend 20 телефонов за 69 минут дали 103 отчёта и 46 разных багов, модель обошлась в $4,62.

## Команды и шаги

```
gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone
cd my-testers && ./setup.sh
gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app -f android_personas=anna,malik -f ios_personas=clara,jonas
bash scripts/collect.sh <run id>
```

На Windows вместо setup.sh: .\setup.ps1. Отчёт: runs/<id>/SUMMARY.md. На плане с 5-часовым лимитом 20 агентов съедают его примерно за 15 минут: запускай по 6–10 телефонов, дешевле с -f model=haiku.

## Учти

Раннеры GitHub бесплатны для публичных репо; закрытое приложение из приватного репо, тогда минуты платные.

## Ссылки

- Источник: https://github.com/pierridotite/mobile-agent-testers
- Ролик: https://youtube.com/shorts/LwAzq7IirlM (Двадцать виртуальных телефонов за час нашли в приложении сорок шесть реальных багов, и всё это обошлось меньше пяти долларов)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=mobile-agent-testers
- Эта страница: https://privatekey7.github.io/links/tools/mobile-agent-testers.md
