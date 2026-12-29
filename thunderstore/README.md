# FullHouse - Bigger Co-op Lobbies for Schedule I

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/fullhouse](https://support.doodesch.de/fullhouse).

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-FullHouse/releases/latest).

> **Bigger co-op lobbies.** Vanilla caps you at 4 players - FullHouse raises the cap (32 by default) so more
> friends can join the same game. Drop it in, host, and fill the lobby. Works on its own, no other lobby mod
> needed.

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/fullhouse.svg)](https://polyfill.doomods.com/mod/fullhouse)

[![MLVScan FullHouse.dll](https://mlvscan.com/attestations/att_ZYJ0Wu1YG598J7n-g8d5eiLa/badge.svg)](https://mlvscan.com/attestations/att_ZYJ0Wu1YG598J7n-g8d5eiLa)

## Features

- **Bigger lobbies, out of the box.** Raises the co-op cap from 4 to **32 by default**.
- **Configurable capacity.** One setting (`Capacity`, 2-250) sets the lobby size. 32 is the tested default.
- **Standalone.** Does the whole job itself - Steam lobby limit, the game's player list, the invite gate and
  the lobby UI. No other lobby mod required.
- **Plays nice with others.** If you run another cap mod too, FullHouse cooperates - the highest cap wins and
  nothing double-patches.
- **Clients follow the host.** A joining player automatically adopts the host's lobby size, so mismatched
  capacity settings still seat everyone.
- **Light-touch.** The lobby layer plus the network transport's client limit, so the extra seats can be
  connected into and not just occupied. Saves and gameplay are left alone.

## Requirements

- **Schedule I** (IL2CPP) with **MelonLoader 0.7.3+**. No other dependencies.
- **Every player in the lobby needs FullHouse** (the host to raise the limit, each client to seat the extras).

## Settings

`Capacity` (default `32`, range 2-250) in `UserData/MelonPreferences.cfg` under `[FullHouse]`. The game was
built for small lobbies, so counts well above 32 can get unstable - start modest.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## License

MIT. See the included LICENSE.md.
