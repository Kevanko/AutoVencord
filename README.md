<div align="center">

# AutoVencord

**Vencord that survives every Discord update.** Set it once — forget it.

**English** · [Русский](README.ru.md)

![AutoVencord](assets/autovencord.gif)

</div>

## Quick start

Run in PowerShell:

```powershell
irm https://get.vencord.ru | iex
```

If the domain is blocked or down, use GitHub directly:

```powershell
irm https://raw.githubusercontent.com/Kevanko/AutoVencord/main/install.ps1 | iex
```

Or download [`AutoVencord-OneClick.bat`](https://github.com/Kevanko/AutoVencord/raw/main/AutoVencord-OneClick.bat) and run it.

In the menu pick **Install** → press **Enter** again to confirm. Done.

> Requires Windows 10/11 and an installed Discord. Language (EN/RU) is picked automatically.

## How it works

On Windows x64 with Discord Stable in its default folder, select Install and type YES to opt into the [unofficial Phoenix beta](https://github.com/Swagi-REDACTED/Vencord-Phoenix/releases/tag/phoenix-beta). It can restart Discord and change shortcuts and startup. Only a subset of plugins is available. The watchdog checks for a new beta revision while Phoenix is closed. A changed installer hash pauses updates. The native loader checks compatibility on new Discord builds. To remove the beta, select Uninstall with Vencord while Phoenix is selected. Classic uses the official CLI separately.

Update existing managed installations from the AutoVencord menu with Discord closed. Stable 2.0.101989 uses a separate verified build without PhoenixSwitcher. MessageLogger colors, pending deletions and forced redraw are limited. Earlier supported builds keep the previous plugin host. This update targets existing Phoenix beta installations. The upstream installer can still reject a fresh installation.

Restart Phoenix and enable **ReadAllNotificationsButton** in **Vencord Settings → Plugins**. Read All marks all servers in the active profile, including muted servers. Direct messages are excluded. [Native changes and build instructions](native/phoenix/README.md).

- A hidden watchdog (Task Scheduler: `AutoVencord Watchdog`) watches the Discord folder.
- When Discord installs a new `app-*` version, it waits for the update to finish.
- If the patch is gone, it runs the official `VencordInstallerCli.exe` and verifies the result.
- Nothing happens while Vencord is already in place.

## Menu

| Item | What it does |
| --- | --- |
| Install | Installs AutoVencord, patches Discord, starts the watchdog |
| Update | Updates AutoVencord (marked with `*` when available) |
| Open Folder | Opens `%LOCALAPPDATA%\AutoVencord` |
| Uninstall | Removes AutoVencord only, or AutoVencord + the Vencord patch |

## Troubleshooting

Discord installed in a custom location:

```powershell
$env:AUTOVENCORD_DISCORD_ROOT = "D:\Path\To\Discord"
irm https://raw.githubusercontent.com/Kevanko/AutoVencord/main/install.ps1 | iex
```

Status and logs:

```powershell
Get-ScheduledTask -TaskName "AutoVencord Watchdog"
notepad "$env:LOCALAPPDATA\AutoVencord\last-action.log"
```

Remove without the menu: run `%LOCALAPPDATA%\AutoVencord\uninstall.bat`.
