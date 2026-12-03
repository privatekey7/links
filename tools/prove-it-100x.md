# prove-it и 100x: Claude Code не скажет «готово», пока не покажет проверку

Раздел: Скиллы. Добавлен в базу: 2026-12-03.
Автор: DeadInternetStudios (автор пишет, что бывший инженер Cursor).

## Что делает

Набор скиллов против «агент сказал готово, а работает наполовину». Лёгкий prove-it — один файл: перед словом «готово» агент обязан запустить настоящую проверку, показать вывод и написать, что проверено, а что нет. Полный 100x режет задачу на блоки, проверяет каждый, отдаёт код на ревью второй модели и пишет отчёт со скриншотами.

## Команды и шаги

```
mkdir -p ~/.claude/skills/prove-it && curl -fsSL https://raw.githubusercontent.com/DeadInternetStudios/100x-engineer-skill/main/standalone/prove-it/SKILL.md -o ~/.claude/skills/prove-it/SKILL.md
curl -fsSLO https://github.com/DeadInternetStudios/100x-engineer-skill/releases/download/v0.1.2/100x-engineer-skill-0.1.2.tgz &&
echo "c8b896f832f4f22059e4421f5cfe2c5d07e2cd64b55df9a8a5f036b81c727321  100x-engineer-skill-0.1.2.tgz" | shasum -a 256 -c - &&
npm install -g ./100x-engineer-skill-0.1.2.tgz &&
100x install
curl.exe -fsSLO https://github.com/DeadInternetStudios/100x-engineer-skill/releases/download/v0.1.2/100x-engineer-skill-0.1.2.tgz
if ((Get-FileHash .\100x-engineer-skill-0.1.2.tgz -Algorithm SHA256).Hash -eq 'c8b896f832f4f22059e4421f5cfe2c5d07e2cd64b55df9a8a5f036b81c727321') { npm install -g .\100x-engineer-skill-0.1.2.tgz; if ($LASTEXITCODE -eq 0) { 100x install } } else { Write-Error 'The checksum does not match. Nothing was installed.' }
/100x-setup
/100x-mockup <идея>
100x config preset lite --global
```

Первая — лёгкий prove-it, команда собрана нами из пути скиллов Claude Code и адреса файла; срабатывает на словах done, fixed, ready, tests green. Вторая (macOS, Linux) и третья (Windows, PowerShell) ставят полный 100x 0.1.2 с проверкой SHA-256. Потом в Claude Code /100x-setup, затем /100x <задача> или /100x-mockup <идея> на 15 минут. Полный 100x идёт часами и ест заметную часть лимита; на Pro включи последнюю команду. Для одной правки хватит prove-it. Нужен Node.js 22+.

## Учти

Beta, версия 0.1.2 от 28.11.2026. Цифры автора (1 000 PR в месяц, откаты меньше 2 %) не проверены. MIT.

## Ссылки

- Источник: https://github.com/DeadInternetStudios/100x-engineer-skill
- Ролик: https://youtube.com/shorts/CrjlFQBbe8M (Нейросеть больше не смеет писать «всё готово», пока на деле не докажет, что код правда работает.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=prove-it-100x
- Эта страница: https://privatekey7.github.io/links/tools/prove-it-100x.md
