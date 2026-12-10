<div align="center">

<img src="media/hero.webp" alt="Flinch, the Flinched mascot, waving on the sign-in screen" width="100%">

# Flinched

**Your VGC games, in one place.**

A desktop app for Pokémon VGC players: Showdown inside the app, every game recorded on its own,
and every tool you need to prepare a tournament in a single window.

[![Version](https://img.shields.io/badge/version-1.8.10-f5c542?style=for-the-badge&labelColor=1a1d26)](https://flinched.app)
[![macOS · Windows · Linux](https://img.shields.io/badge/macOS%20·%20Windows%20·%20Linux-desktop-f5c542?style=for-the-badge&labelColor=1a1d26)](https://flinched.app/#descargar)
[![Electron](https://img.shields.io/badge/Electron-33-47848F?style=for-the-badge&logo=electron&logoColor=white&labelColor=1a1d26)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white&labelColor=1a1d26)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=1a1d26)](https://www.typescriptlang.org/)

[**flinched.app**](https://flinched.app) · [Download](https://flinched.app/#descargar) · [Features](#features) · [How it's built](#how-its-built) · [Problems we solved](#problems-we-solved) · [Timeline](#timeline)

</div>

<br>

> This repository is the **showcase and documentation** of Flinched. The app's source code is private.
> Every animation here is a real recording of the app at **60 fps**, made frame by frame with a virtual clock
> (see [how](#recording-this-page)). Each one has an MP4 version in [`media/`](media).

<br>

## What it is

You play on Showdown as always, but inside Flinched, and every game is recorded when it ends: leads,
backs, megas, moves, the opponent's team, open or closed team sheet, the best-of-three set, your ELO, your
GXE and the replay. With that, the **Dashboard** tells you what works and what doesn't, and the
**Document** builds your tournament prep doc for you.

Everything lives in your account: sign in from another computer and your games, sessions and boxes are there.

<br>

## Features

### Dashboard

Your session in numbers, no spreadsheets: win rate, which lead pair wins you the most games, which
Pokémon your win rate drops against, how many G1s you win and how many sets you close after, plus your
official Showdown ELO and GXE. Filter by result, by your lead, by your back or by one opponent, and
everything recalculates instantly.

<img src="media/dashboard.webp" alt="The Dashboard filtered by wins, by losses and by one opponent: the numbers change instantly" width="100%">

<sub>[MP4](media/dashboard.mp4)</sub>

### Games, grouped by Bo3

Games from the same set group themselves into their Bo3, with the result and each game on its own, so
you see where it went wrong and what the opponent changed between games. Every game keeps a note and its
replay (uploaded to Showdown and also saved locally).

<img src="media/partidas.webp" alt="A Bo3 opens with its games and a note is typed into the first one" width="100%">

<sub>[MP4](media/partidas.mp4)</sub>

### Teambuilder

Build your team with the Pokémon Champions roster in an arena with HD animated sprites, each one at the
height of its real size. Pick a Pokémon and your saved sets show up; tournament top-cut teams load with
one click; illegal picks for the session's regulation are flagged in red; "Import to Showdown" leaves
the team ready to play.

<img src="media/teambuilder.webp" alt="The Teambuilder: switching from one Pokémon to another in the arena changes its editor" width="100%">

<sub>[MP4](media/teambuilder.mp4)</sub>

### Damage calculator

One-on-one damage with the whole field: weather (which shows up in the arena), terrain, rooms, screens,
Intimidate, crits and the roll you want. The head-to-head tells you who wins the duel and on which turn.
During a game it fills itself in with what's happening.

<img src="media/calculadora.webp" alt="The calculator: with sun and Trick Room the head-to-head flips from losing to winning on turn 2" width="100%">

<sub>[MP4](media/calculadora.mp4)</sub>

### Document: your prep doc as a PDF

The *VGC Team Prep Doc* built from your own data (matchup guide, key sets and calcs, replays by matchup,
bulk calcs), editable before you download it. Type straight on the page, add blocks and HD sprites,
resize any image by its handles and drop in tables of any size.

<img src="media/documento.webp" alt="The Document: a sprite is added, enlarged by dragging its corner, centred, and a 4 by 5 table is inserted" width="100%">

<sub>[MP4](media/documento.mp4)</sub>

### And also

<table>
  <tr>
    <td width="50%"><img src="media/matchups.webp" alt="Matchups"><br><b>Matchups</b><br>The meta's archetypes from last month's tournaments, with pick rates and what each Pokémon runs, and your plan against each one with your real record.</td>
    <td width="50%"><img src="media/multicalc.webp" alt="Multicalc"><br><b>Multicalc</b><br>Two against two, turn by turn, like a real doubles game: every play of yours against every play of theirs.</td>
  </tr>
  <tr>
    <td colspan="2"><img src="media/equipo.webp" alt="Your team" width="100%"><br><b>Your team</b><br>How each of your six performs in your games: win rate when you bring it, best partners, what it struggles against, and the versions of your team over time.</td>
  </tr>
</table>

- **MI PC and Team Box.** Your saved sets and teams, shared by all your sessions; send them to the Teambuilder, the calculator or Showdown.
- **EVs optimizer.** Import your team and the teams you expect to face: it finds the spread and nature that outspeed, survive and KO the most opponents.

- **Flinch, your assistant.** The mascot introduces itself and gives you a tour with an example team ready to go.
- **Sessions.** Each stage of your prep (a tournament, a team, a version) with its own games, team and regulation.
- **Friends and chat.** Shared sessions and boxes in real time, and a friends list with chat.
- **Six languages.** English, Spanish, French, Italian, Portuguese and German.
- **One-click updates.** The app checks for new versions and updates itself without reinstalling (signed packages).

<br>

## How it's built

### Languages

| Language | Lines | Where |
|---|---:|---|
| TypeScript (`.ts` + `.tsx`) | ~23,600 | The app: Electron main process and the React UI |
| JavaScript (`.js` + `.mjs`) | ~20,300 | Calculator, multicalc and teambuilder engines; the server; build scripts |
| CSS | ~6,200 | Every screen, hand-written, no UI framework |
| Python | ~3,400 | Tournament data pipeline (meta archetypes, top-cut teams, legality lists) and sprite interpolation |
| HTML | ~1,500 | The website and the PDF templates |

**The code speaks Spanish.** Identifiers, comments and commit messages are written in Spanish
(`partidas`, `sesion`, `useCuenta`, `models/motor/`), because that's the language the project is thought
in. Comments explain *why*, not *what*. The UI is translated: every string is written as `t('texto en
español')` and the Spanish text is the key into each language's dictionary. A check (`npm run idiomas`)
fails the build if any string is missing a translation.

### Architecture

```mermaid
flowchart LR
  subgraph App["Desktop app (Electron)"]
    UI["Renderer · React + TypeScript<br>MVVM: models · viewmodels · views"]
    Main["Main process<br>account · games · images · replays · updates"]
    SD["Showdown in a webview<br>(its websocket is read, never modified)"]
    UI <-- "IPC (preload)" --> Main
    SD -- "battle messages" --> Main
  end
  Main -- "HTTPS" --> Srv["flinched.app<br>Node 24 · Postgres 17"]
  Srv --> Stripe["Stripe<br>(Pro)"]
  Srv --> Datos["Tournament data<br>and HD sprites"]
```

- **`src/` in MVVM.** `models/` holds data and pure logic (stats, sets, the document, the damage engine,
  replay parsers), `viewmodels/` the state of each part in React hooks, `views/` the screens.
- **`electron/`.** The main process: window and webviews, the Showdown bridge, account, games, replays and
  signed updates.
- **`servidor/`.** Accounts, games, Pro with Stripe, tournament data, the website and the update feed.
  Node 24 with Postgres, and `pg` as its only dependency.
- **Security.** `contextIsolation` and `sandbox` on, no Node in the page; every IPC parameter is checked;
  a strict CSP in the packaged app; webviews can only open Showdown and the replay viewer; the account
  token is encrypted with the system keychain; updates only install with Flinched's ed25519 signature.
  On the server: scrypt passwords, hashed tokens, rate limiting by IP and account, and signed Stripe webhooks.

<br>

## Problems we solved

<details open>
<summary><b>Recording Showdown games without touching Showdown</b></summary>

Flinched doesn't inject anything into Showdown or play for you. Showdown runs in an isolated `<webview>`
and the app listens to what the server sends the page: the same protocol replays are made of. When a
battle ends, it's parsed into a game: teams, leads, backs, megas, moves, the Bo3 it belongs to, ELO and GXE.
</details>

<details>
<summary><b>Web app or desktop app?</b></summary>

We tested a web version seriously. Showdown refuses to load inside an iframe, and its login doesn't allow
CORS, so a website can't sign you in. A proxy or a remote browser would send everyone's passwords and
games through our servers. A spectator-only website works, but you couldn't play from it. The desktop
app runs on each player's own computer and IP, so Flinched stays a desktop app.
</details>

<details>
<summary><b>An account that never loses your work</b></summary>

The first version synced the whole account as one block. One player signed in on a new PC, created a
test session and that fresh, nearly empty block replaced the account on the server. We recovered it from
the database's write-ahead log, then rebuilt sync from scratch: every session, set and team is now
**its own row** with its change time and deletion marks, and each PC uploads only what it changed.
Hourly snapshots keep 48 versions per account. Then we moved the server from SQLite to Postgres:
rehearsed on a real copy first, then migrated in production with every account and game checked and
a few seconds of downtime.
</details>

<details>
<summary><b>Updates in one click, safely</b></summary>

Unsigned installers are a pain, so after the first install the app updates itself: it downloads the new
version, checks its ed25519 signature and loads it on the next start, without reinstalling. Without a
valid signature, nothing gets installed.
</details>

<details>
<summary><b>Animated sprites at 60 fps</b></summary>

Pokémon sprites are GIFs at a much lower frame rate. A Python script interpolates them to 60 fps,
converts them to WebP and the server serves them: 389 HD sprites and 742 Showdown sprites, everywhere
in the app.
</details>

<details>
<summary><b>A new regulation before Showdown had it</b></summary>

Reg M-D came out on 2 December. Flinched shipped it the same day, before Showdown and the usual data
sites had it: new Pokémon, megas and items added by hand, legality lists per regulation, and a
Teambuilder that flags illegal picks in red and imports to Showdown with the session's format.
</details>

<details>
<summary><b>One screen, no scrolling</b></summary>

Every section fits in one window, from 1024×640 to 2560×1440, and you get around by clicking, never by
scrolling. Boxes shrink to fit and lists have filters instead of growing forever.
</details>

<details>
<summary><b>A note that "didn't save"</b></summary>

Shared sessions refresh every 15 seconds. A response that left the server *before* your edit could arrive
*after* it and overwrite your note. Now a response older than your last change is ignored.
</details>

<details>
<summary><b>A render loop found while recording this page</b></summary>

The sign-in screen kept the CPU busy with React's "Maximum update depth exceeded". The cause: without an
account, the friends list was `null`, so `lista?.recibidas ?? []` built a **new empty array on every
render**, which re-ran an effect that always set new state. Memoizing the array and returning the same
state when nothing changes fixed it. It showed up because the recorder drives the app with a virtual clock
and froze on the first frame.
</details>

<br>

## Timeline

| When | What |
|---|---|
| 29 Oct 2026 | First commit |
| 5 Nov | Damage calculator, EVs optimizer, multicalc |
| **10 Nov** | **Flinched 1.0**, Pro with Stripe, HD sprites |
| 11 Nov | The editable prep doc; **six languages** |
| 13 Nov | Self-updating app |
| 14 Nov | New Dashboard |
| 23 Nov | Flinched for Linux; one regulation per session |
| 25 Nov | Item-by-item account sync and the move to Postgres |
| 1–2 Dec | Matchups, **Reg M-D on release day**, 3D models, friends and chat |
| 6 Dec | Sprites at 60 fps; Pro for 3, 6 or 12 months |

### Time spent

| | |
|---|---:|
| Calendar time | 6 weeks (29 Oct → 10 Dec 2026) |
| Commits | 298 |
| Releases | 58 (v0.2 → v1.8.10) |
| Days of work | 32+ |
| Hours of active work | ~135+ |

<sub>Hours are counted from logged working sessions in 15-minute blocks (from 5 Nov on), so the real figure is higher.</sub>

<br>

## Lab: an AI that plays VGC

Alongside the app there's a research project: an AI that plays full VGC games on the Showdown simulator
to judge, tune and invent teams. It searches a few turns ahead at key moments, predicts what
human players do (trained on 27,000+ decisions from 1,500 tournament replays, 57% accuracy on unseen
games), learns from hundreds of thousands of self-play positions on 96 cloud cores, and tests EV spreads by
playing hundreds of games against the current meta. Its best team so far wins ~61% against the 149 most
recent tournament teams.

<br>

## Recording this page

The animations are recorded by an Electron script that drives the app's demo with a **virtual clock**:
timers, `requestAnimationFrame`, CSS animations and `Date` advance exactly 1/60 s per frame, the page
paints, the frame goes to ffmpeg. However long a capture takes, the video comes out at a perfect 60 fps.
The cursor is drawn by the page itself. Each recording is then converted to H.264 and to an animated WebP
that GitHub plays inline.

<br>

<div align="center">
<sub>© 2026 Flinched · Pokémon is a trademark of Nintendo, Game Freak and Creatures. Flinched is not affiliated with them or with Pokémon Showdown.</sub>
</div>
