# FullHouse - Bigger Co-op Lobbies

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/fullhouse](https://support.doodesch.de/fullhouse).

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-FullHouse/releases/latest).

📖 **Documentation:** [docs.doodesch.de/mods/fullhouse/](https://docs.doodesch.de/mods/fullhouse/)

> Vanilla Schedule I caps co-op at 4 players. FullHouse raises that cap so more friends can join the same
> game - drop it in, host, and fill the lobby. It works on its own, needs no other lobby mod, and stays out
> of the way of the ones you already run.

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![Status](https://img.shields.io/badge/status-working-brightgreen)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/fullhouse.svg)](https://polyfill.doomods.com/mod/fullhouse)

[![MLVScan FullHouse.dll](https://mlvscan.com/attestations/att_ZYJ0Wu1YG598J7n-g8d5eiLa/badge.svg)](https://mlvscan.com/attestations/att_ZYJ0Wu1YG598J7n-g8d5eiLa)

## Features

- **Bigger lobbies, out of the box.** Raises the co-op cap from 4 to **32 by default** - host a lobby and
  invite more friends than the base game ever let you.
- **Configurable capacity.** One setting (`Capacity`, 2-250) sets how many players a lobby seats. 32 is the
  tested default; higher works but the game was built for small lobbies, so expect it to get rough.
- **Standalone - no other lobby mod required.** FullHouse does the whole job itself: the Steam lobby member
  limit, the game's internal player list, the invite gate and the lobby UI slots.
- **Plays nice with others.** If you already run another cap mod, FullHouse cooperates instead of fighting -
  the highest cap wins, and it never double-patches or lowers anyone's limit.
- **Clients follow the host.** A joining player automatically adopts the host's lobby size (read from the
  Steam lobby, no extra networking), so mismatched capacity settings still seat everyone the host admits.
- **Light-touch.** It patches the lobby layer (Steam lobby + the game's own `Lobby`/`LobbyInterface`) and
  raises the network transport's client limit so the extra seats can actually be connected into. Saves and
  gameplay are left alone.

## Requirements

| Component | Version / Source |
|---|---|
| Schedule I | IL2CPP (current Steam public build) |
| MelonLoader | `0.7.3+` |

No other dependencies - just MelonLoader. **Every player in the lobby needs FullHouse** (the host to raise
the limit, each client to seat the extra players).

## Installation

### Recommended: a Thunderstore mod manager

Install with r2modman / Gale from the Schedule I community; MelonLoader is pulled in automatically. Make
sure everyone in your group installs it.

### Manual

1. Install **MelonLoader 0.7.3** for Schedule I.
2. Drop **`FullHouse.dll`** into your Schedule I `Mods/` folder.
3. Have every player do the same.

## Configuration

Settings live in `UserData/MelonPreferences.cfg` under `[FullHouse]`.

| Setting | Default | What it does |
|---|---|---|
| `Capacity` | `32` | Maximum players a lobby seats (2-250). Values above 32 are untested and may get unstable. |

Editing the file takes effect on the next launch.

## How it works

The cap is enforced in two places, and both have to move. On the lobby side, FullHouse grows the game's
fixed 4-slot player array to your capacity, raises the Steam lobby member limit once the lobby exists,
opens the invite gate, and clones the lobby UI so all the slots show. On the network side it raises the
transport's own client limit - without that, seats beyond the vanilla count can be occupied in the lobby
but never connected into, and the joining player just waits on the loading screen.

It never replaces the game's lobby creation and adds no networking of its own, which keeps it resilient
across game updates.

The game's world sync and saves were designed around small lobbies, so very high player counts can be rough.
Start modest and see how your session holds up.

## Compatibility

Safe to run alongside other lobby-cap mods - FullHouse only ever raises the cap and coordinates so two mods
never conflict. All players in a lobby should run the same set of mods.

## Where the source lives

This repository has no `.cs` file, which surprises most people who open it. That is deliberate: the entire
engine is one file, [`fullhouse/FullHouse.cs`](https://github.com/DooDesch-Mods/ScheduleOne-Stash/blob/main/fullhouse/FullHouse.cs)
in the public [ScheduleOne-Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) repo, and it is
compiled from there rather than copied here. Side Hustle links the same file, so a fix lands in both
without anyone keeping two copies in sync.

To build it yourself, check Stash out next to this repo (`../Stash`) - the project file picks it up from
there, and the release workflow does the same with a checkout subfolder.

## Build it yourself

You need Windows, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and Schedule I with MelonLoader and
this mod's requirements installed. Start the game once with them, then run this in an empty folder:

```powershell
git clone https://github.com/DooDesch-Mods/ScheduleOne-Stash Stash
git clone https://github.com/DooDesch-Mods/ScheduleOne-FullHouse
powershell -ExecutionPolicy Bypass -File Stash/tools/copy-game-libs.ps1 -GameRoot "C:\Program Files (x86)\Steam\steamapps\common\Schedule I"
dotnet build ScheduleOne-FullHouse -c Release
```

The DLL is in `ScheduleOne-FullHouse/bin/Release/net6.0/`. [Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) holds the build files my mods share, and the
script copies the DLLs you need out of your own game. Pull requests are welcome.

## Use as a dependency

FullHouse is a finished mod and has no public API. If your mod needs part of what it does, ask first instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Open an issue and describe what your mod needs. I will tell you the best way to get it.
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-FullHouse/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## Credits

- **DooDesch** - mod author.

## License

Provided as-is under the [MIT License](LICENSE.md).
