<div align="center">

# AutoVencord

**Vencord, который не слетает после обновлений Discord.** Поставил один раз — и забыл.

[English](README.md) · **Русский**

![AutoVencord](assets/autovencord.gif)

</div>

## Быстрый старт

Запусти в PowerShell:

```powershell
irm https://get.vencord.ru | iex
```

Если домен недоступен — то же самое напрямую с GitHub:

```powershell
irm https://raw.githubusercontent.com/Kevanko/AutoVencord/main/install.ps1 | iex
```

Или скачай [`AutoVencord-OneClick.bat`](https://github.com/Kevanko/AutoVencord/raw/main/AutoVencord-OneClick.bat) и запусти его.

В меню выбери **Установить** → ещё раз **Enter** для подтверждения. Готово.

> Нужны Windows 10/11 и установленный Discord. Язык (RU/EN) выбирается автоматически.

## Как это работает

Для Discord Stable в стандартной папке Windows x64 выберите «Установить» и введите YES, чтобы подключить [неофициальную бету Phoenix](https://github.com/Swagi-REDACTED/Vencord-Phoenix/releases/tag/phoenix-beta). Она может перезапустить Discord, меняет ярлыки и автозапуск. Доступна часть плагинов. Watchdog проверяет обновления беты, когда Phoenix закрыт. При смене хэша установщика обновление приостанавливается. Новые сборки проверяет нативный загрузчик. Чтобы убрать бету, при выбранном Phoenix запустите удаление вместе с Vencord. Для Electron используется отдельный официальный CLI.

Для обновления установленной беты закройте Discord полностью и выберите «Обновить» в меню AutoVencord. Для Stable 2.0.101989 используется отдельная сборка без PhoenixSwitcher. Есть ограничения в окраске сообщений, обработке удаления и принудительной перерисовке. На старых поддерживаемых версиях сохраняется прежний модуль плагинов. При первой установке сторонний установщик беты всё ещё может отклонить новую версию Discord.

Перезапустите Phoenix и включите **ReadAllNotificationsButton** в **Vencord Settings → Plugins**. Кнопка Read All под «Главной» помечает прочитанными все серверы активного профиля, включая заглушённые. Личные сообщения остаются без изменений. [Исходники изменений и сборка](native/phoenix/README.md).

- Скрытый watchdog (задача Планировщика `AutoVencord Watchdog`) следит за папкой Discord.
- Когда Discord ставит новую версию `app-*`, он ждёт окончания обновления.
- Если патч слетел — запускает официальный `VencordInstallerCli.exe` и проверяет результат.
- Если Vencord на месте — ничего не делает.

## Меню

| Пункт | Что делает |
| --- | --- |
| Установить | Ставит AutoVencord, патчит Discord, запускает watchdog |
| Обновить | Обновляет AutoVencord (помечен `*`, когда есть обновление) |
| Открыть папку | Открывает `%LOCALAPPDATA%\AutoVencord` |
| Удалить | Удаляет только AutoVencord или AutoVencord + патч Vencord |

## Если что-то не так

Discord установлен в нестандартную папку:

```powershell
$env:AUTOVENCORD_DISCORD_ROOT = "D:\Path\To\Discord"
irm https://raw.githubusercontent.com/Kevanko/AutoVencord/main/install.ps1 | iex
```

Статус и логи:

```powershell
Get-ScheduledTask -TaskName "AutoVencord Watchdog"
notepad "$env:LOCALAPPDATA\AutoVencord\last-action.log"
```

Удалить без меню: запусти `%LOCALAPPDATA%\AutoVencord\uninstall.bat`.
