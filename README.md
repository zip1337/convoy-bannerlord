<p align="center"><img src="images/logo.png" alt="CONVOY" width="640"></p>

# CONVOY

**Escort. Intercept. Deliver.** A multiplayer game mode for Mount & Blade II: Bannerlord, in development by [zip1337](https://zip1337.blog).

> This page presents the project. The source code is private and there is no public download yet.

**[Türkçe](#türkçe)**

<p align="center"><img src="images/hud-concept.png" alt="HUD concept art" width="820"><br><em>Concept art, not an in-game screenshot</em></p>

## How it plays

A supply train has to reach a besieged fort.

- **Escorts** move the wagons by staying near them, and repair the ones that break.
- **Interceptors** stop the train by standing in the road and breaking the wagons.
- **Checkpoints** add time and reinforcements, and move both teams' spawns forward.
- A broken wagon halts the whole convoy until it is repaired or cut loose.

<p align="center"><img src="images/battlefield.png" alt="Battlefield layout" width="820"></p>

## Status

| Part | State |
|---|---|
| Rules engine, server and client modules | Written, covered by 145 automated tests |
| HUD | Written, checked against the game's interface files |
| First playable map | Not built yet |
| Testing in the game | Not done yet |

## Technical overview

- Every gameplay rule runs without the game engine, so it can be tested in seconds
- The server decides everything; clients only display the state they receive
- Network updates are tested under simulated packet loss of up to 25%
- 59 settings for balancing

## Contact

Follow the project here, or reach me through [zip1337.blog](https://zip1337.blog).

## Türkçe

CONVOY, Bannerlord için geliştirdiğim çok oyunculu bir konvoy modu. Bir takım arabaları kaleye ulaştırmaya çalışır, diğeri yolu keser ve arabaları bozar. Kuralları yazıldı ve 145 otomatik testten geçiyor; oynanabilir ilk harita ve oyun içi denemeler henüz yapılmadı.

Bu sayfa projeyi tanıtır. Kaynak kodu gizlidir ve henüz herkese açık bir indirme yoktur.

---

© 2026 zip1337. All rights reserved. Mount & Blade II: Bannerlord and TaleWorlds are trademarks of TaleWorlds Entertainment. This is an unofficial mod and is not affiliated with or endorsed by TaleWorlds Entertainment.
