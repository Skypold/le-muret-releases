<img src="logo.svg" width="96" alt="Le Muret logo">

# Le Muret

[Français](README.md) · **English**

A sim racing telemetry app for **Assetto Corsa EVO**, **F1 25** and **Forza Horizon 6**, plus a pit wall for **F1 Manager 2024**. Le Muret records every lap, shows you where you lose time, talks to you while you drive and keeps track of your setups. Free, one `LeMuret.exe` file, nothing to install. "Le muret des stands" is French for the pit wall.

**[⬇ Download the latest version](https://github.com/Skypold/le-muret-releases/releases/latest)** · **[💬 Join the Discord](https://discord.gg/7C6tNtNkBY)**

![Home: one photo and one colour per game](captures/home.jpg)

![Session debrief: best lap, goal and the corners where you lose time](captures/debrief.jpg)

## What it does

- **Session debrief**: your best lap, the two corners where you lose the most, and one goal set for your level.
- **Weekly goals**: track days, clean laps and corner goals, based on your previous weeks.
- **Friend's lap**: send your best lap as a file, no account needed. Each of you sees which corners the other is faster in, and why.
- **Phone as a second screen**: scan a QR code to get the gap to reference, times, fuel and tyres live over your Wi-Fi.
- **Training plan**: one goal per session, five steps, three levels, and a week-by-week chart.
- **Endurance strategy**: several pit plans compared, from your measured consumption and lap times.
- **Le Mans Ultimate, in test phase**: laps, standings, fuel, energy, tyres and pit advice. Not yet confirmed on track: tell us on Discord what is wrong.
- **Automatic lap recording**: speed, brakes, throttle, gear, steering, tyres and fuel.
- **Corner-by-corner analysis** against your reference lap: braking point, minimum speed, corner exit.
- **A reference that improves corner by corner**: your best passes, including the following straight, replace those of the reference lap for the overlay and the coach.
- **Voice coach**: a few seconds before braking, at most 3 short calls per lap. Windows voices, or natural voices you can download once and use offline.
- **In-game overlay**: delta, sectors, braking bar and a debrief of each corner.
- **Setup advice for your driving style**: say how you like your car, get one change to try at a time (exact values in F1 25), then Le Muret compares your lap times and tells you to keep or undo it.
- **Setup sharing**: send a file to a friend, who can compare it with their own setup and copy it into AC EVO in one click. For F1 25, the values must be entered in the garage.
- **Drift mode** (AC EVO and Forza Horizon 6): a live score with a multiplier, like in a skateboarding game, and your best runs ranked by track and car.
- **Pit wall for F1 Manager 2024**: live standings, tyres, stop plans and rival strategies.
- **Car setup finder for F1 Manager 2024**: enter the driver's feedback, and Le Muret suggests the next run until the setup is ideal.

![A friend's lap compared with yours, sample data](captures/friend.jpg)

![Phone as a second screen, made-up race](captures/phone.jpg)

![Training plan, sample data](captures/plan.jpg)

![Weekly goals](captures/week.jpg)

![Drift score over the game, demo values](captures/drift.png)

![Finding the ideal setup in F1 Manager 2024](captures/car-setup.jpg)

## Install

1. Download `LeMuret.exe` from the [latest version](https://github.com/Skypold/le-muret-releases/releases/latest) and put it in a folder of your own.
2. Run it. Windows may show "Windows protected your PC" (the app is not signed): click **More info**, then **Run anyway**.
3. An assistant asks for your driver name, your game and the voice. The app follows your Windows language; you can change it in Settings.

Your sessions stay on your PC, in `C:\Users\<name>\Le Muret`. Updates never touch them. Your sessions are never sent over the Internet: see [SECURITY.md](SECURITY.md).

## Game settings

| Game | Where | Setting |
|---|---|---|
| Assetto Corsa EVO | nothing to set | Le Muret reads the game's shared memory |
| F1 25 | Settings > Telemetry | UDP on, broadcast off, IP `127.0.0.1`, port `20777`, 60 Hz, UDP format 2025 |
| Forza Horizon 6 | Settings > HUD and Gameplay | Data Out on, IP `127.0.0.1`, port `5400` |
| Le Mans Ultimate (test phase) | Settings > Gameplay | Enable Plugins ON, then restart the game |

**Phone as a second screen:** Settings > Phone as a second screen, then scan the QR code. The phone must be on the same Wi-Fi as the PC.

**F1 25 on a console, or all your sessions on another device:** turn on network access in Settings, then restart Le Muret. On the console, use your PC's IP address instead of `127.0.0.1`. Keep this for your home network.

Setup sharing to AC EVO is brand new: if a copied setup does not show up in the game, tell us on Discord.

Drift mode is a first version. Games provide neither track edges nor painted zones, so Le Muret places its own zones from the known corners of the track. There are no zones in free roam.

Windows only. Release notes are in French. Voice credits are in the [French page](README.md#voix-naturelles).

## Author

Paul-Émile Ducatel. Le Muret is not affiliated with any game publisher. The source code is not public; this repository only holds the downloads.
