# Проверка: не умирает ли диск в твоём компьютере (три команды и ИИ)

Раздел: Промпты. Добавлен в базу: 2026-12-01.
Автор: Зденек Дворжак (GeekLife.cz), диагностика в Claude Code.

## Что делает

Windows тормозит, а виноват не процессор, а изношенный системный диск. Автор нашёл у себя SSD со здоровьем 0 %, 70 °C и износом около 340 % от гарантии, а Windows ещё 3 ноября записала ошибку диска, о которой он 23 дня не знал. Команды PowerShell показывают здоровье, износ и ошибки, вывод можно вставить в Claude или ChatGPT.

## Команды и шаги

```
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus
Get-PhysicalDisk | Get-StorageReliabilityCounter | Select-Object DeviceId, Wear, Temperature, TemperatureMax, PowerOnHours, ReadErrorsTotal, WriteErrorsTotal
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='storahci','stornvme','disk'} -MaxEvents 20 -ErrorAction SilentlyContinue | Format-Table TimeCreated, Id, ProviderName, Message -Wrap
winget install CrystalDewWorld.CrystalDiskInfo
Компьютер с Windows сильно тормозит, железо хорошее. Вот вывод команд и окно CrystalDiskInfo. Найди причину. Только читай, ничего не меняй. Отдели то, что точно видно в выводе, от догадок.
```

Первая: здоровье всех дисков (Пуск → PowerShell). Вторая: износ, температура и ошибки, только в PowerShell от администратора, без него «отказано в доступе». Третья: ошибки диска в журнале Windows, пусто значит ошибок нет. CrystalDiskInfo: жёлтый «требует внимания», красный «плохо», снимок окна в чат. Последнее — промпт для чата с выводом команд. Все команды только читают. Поле Wear у многих дисков пустое, это нормально.

## Учти

Если диск «плохо» или есть ошибки 129: сразу копия важных файлов, потом замена диска. ИИ находит причину, но диск не чинит.

## Ссылки

- Источник: https://www.geeklife.cz/claude-diagnostika-pocitace-windows/
- Ролик: https://youtube.com/shorts/hdXUkq8S5kY (Мощный компьютер жутко тормозил на ровном месте, а нейросеть за минуту выяснила, что системный диск вот-вот умрёт.)
- Карточка в Telegram: https://t.me/privatekey_ai_bot/base?startapp=disk-health-check
- Эта страница: https://privatekey7.github.io/links/tools/disk-health-check.md
