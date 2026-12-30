# Bares

A lightweight Windows taskbar utility built with Python and PyQt5. Includes quick web search via Google, Yandex, and DuckDuckGo, a customizable clock, hide/show controls, 5 fully customizable function buttons, and Rocket Mode for dynamically adjusting the priority of the active application.

Run it as Administrator. Supports Windows 10 and Windows 11.

On the first launch, the program automatically installs the required Python packages. This usually takes about 1–2 minutes, depending on your internet speed. After that, every time you start the program, it checks the libraries and updates them if a new version is available — normally 1–3 seconds, longer only if an update needs to be downloaded.

**Required pip packages:** PyQt5 · pywin32 · psutil

## Rocket Mode

Rocket Mode monitors which window is active and changes that application's Windows CPU priority to the level you select. When you switch windows, the previous process returns to Normal priority and the newly focused application receives the selected level. It does not close or pause background apps, overclock your PC, or directly increase GPU performance.

This can be useful when several applications or games are running and competing for CPU time. Giving the game you're currently using a higher priority may help Windows schedule it ahead of lower-priority background work, which can improve responsiveness or reduce some CPU-related stutter. When you choose a priority level that suits your system and workload, Rocket Mode can make a noticeable difference to responsiveness—especially when background apps are competing for CPU time. It cannot guarantee higher or stable FPS: the result depends on what is limiting performance, and it may make little difference when a game is limited by the GPU, memory, thermals, or another bottleneck.

**Use priority levels carefully.** High or Realtime priority does not give an application more CPU capacity; it only changes scheduling preference. Realtime can make Windows or other applications unresponsive, so it is generally best to avoid it. System and shell processes (Explorer, DWM, System Settings, etc.) are excluded automatically. Requires Administrator privileges since changing another process's priority needs elevation.

**Priority levels:** Realtime, High, Above Normal, Normal, Below Normal, Idle

### 🚀 Technical Advantages
- **WinEventHook-based** — detects active-window changes without relying on a continuous polling loop
- **System process shielding** — excludes protected system and shell processes from priority changes
- **Six priority tiers** — choose from Realtime to Idle
- **Event-driven monitoring** — avoids polling work between window-change events; actual resource use depends on the system
- **Clean shutdown** — monitoring is stopped when the application exits

## Custom Function Buttons

Five customizable slots sit to the right of the Rocket Mode button. Each starts empty, shown as **"+"**.

**Assigning a slot** — right-click (or left-click) an empty slot to choose:
| Option | What it does |
|---|---|
| **CMD** | Save a command; the dialog clearly states it will run **as Administrator**. Runs elevated (`runas`) in a persistent CMD window. |
| **PowerShell** | Same as above, elevated PowerShell (`-NoExit`). |
| **Select Installed Software** | Scans your Start Menu shortcuts with a searchable picker → pick one → **Add**. Includes an **Advanced: Browse Files...** button to pick *any* file/executable directly from disk. |
| **Web Page** | Enter a URL; opens in your default browser. |

An assigned slot can be **reassigned** or **removed** via right-click at any time. Left-clicking a filled slot runs its action immediately.

## Settings

Everything — search engine, Rocket Mode priority, window position, and all 5 function-button assignments — is saved automatically to:

```
%USERPROFILE%\Bares_ayarların.txt
```

(plain JSON). Loaded automatically on next launch — no setup needed.

## License

Bares License
Copyright © 2026 BERKASCEK
Redistribution prohibited.
