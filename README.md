<p align="center">
  <img src="docs/banner.svg" alt="VALENCED=MODS in 3D blocks. A private Discord client lab: Message Presets, with 11 built-in commands and results only you can see." width="100%">
</p>

<h3 align="center"><i>Eleven slash commands that turn Discord on Android into a moderator's workbench.</i></h3>

<p align="center">
  <img alt="Version 1.13.1-share" src="https://img.shields.io/badge/version-1.13.1--share-8B5CF6?style=for-the-badge&labelColor=1E1B2E">
  <img alt="Plugin tests: 205 of 205 passed" src="https://img.shields.io/badge/plugin_tests-205_of_205-6D28D9?style=for-the-badge&labelColor=1E1B2E">
  <img alt="Phone test: not run yet" src="https://img.shields.io/badge/phone_test-not_run_yet-FFB627?style=for-the-badge&labelColor=1E1B2E">
  <br>
  <img alt="Runs on Android" src="https://img.shields.io/badge/runs_on-Android-4C1D95?style=for-the-badge&labelColor=1E1B2E&logo=android&logoColor=white">
  <img alt="Client: Valenced" src="https://img.shields.io/badge/client-Valenced-5B21B6?style=for-the-badge&labelColor=1E1B2E&logo=discord&logoColor=white">
  <img alt="Access: private" src="https://img.shields.io/badge/access-private-C4B5FD?style=for-the-badge&labelColor=1E1B2E&logo=github&logoColor=white">
</p>

<p align="center">
  <img src="docs/terminal.svg" alt="A terminal typing out commands. /serverstats opens with 0 requests, /find starts with what's already on the phone, /farmscan shows its reasons, /tldr sums up three hours of chat." width="100%">
</p>

<p align="center">
  <a href="#-commands">Commands</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-how-it-stacks">How it stacks</a> ·
  <a href="#-the-journey">Journey</a> ·
  <a href="COMMANDS.md">All options</a> ·
  <a href="STATUS.md">Status</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

> [!IMPORTANT]
> **1.13.1-share has passed its tests on a computer, but hasn't been tried on a phone.** Treat it as a test version. See [STATUS.md](STATUS.md).

<img src="docs/divider.svg" alt="" width="100%">

## ◆ Commands

<img src="docs/commands.svg" alt="Eleven keys in four rows. Scan: /scan, /scanchannel, /scanmembers. Detect: /farmscan, /ledger, /live. Look up: /find, /serverstats. Catch up: /tldr, /tldrsum, /results." width="100%">

| Command | What it does | Since |
|---|---|:---:|
| **`/scan`** | Checks one person's posts, name and bio | 1.3 |
| **`/scanchannel`** | Checks a whole channel for rule breaking | 1.3 |
| **`/scanmembers`** | Checks loaded members for scam names and new accounts | 1.4 |
| **`/farmscan`** | Gives accounts a bot %, with reasons | 1.11 |
| **`/ledger`** | Tracks suspected bots and your verdict on each | 1.11 |
| **`/live`** | Quiet alerts for flagged posts and joins as they happen | 1.3 |
| **`/find`** | Searches a channel for keywords, embeds included | 1.12 |
| **`/serverstats`** | X-ray of the server it's run in, in ten views | 1.13 |
| **`/tldr`** | Sums up what you missed, entirely on the phone | 1.9 |
| **`/tldrsum`** | Writes a recap in one of six tones | 1.10 |
| **`/results`** | Reopens recent results; Keep saves them | 1.6 |

<sub>Every option is in <a href="COMMANDS.md">COMMANDS.md</a>. Presets made in the plugin itself still work alongside these.</sub>

<img src="docs/divider.svg" alt="" width="100%">

## ◆ Install

1. Download [`dariuss.message-presets-1.13.1-share.zip`](builds/dariuss.message-presets-1.13.1-share.zip).
2. In Discord, go to **Settings → Valenced → Plugins → gear → Advanced → Install from file**.
3. Reload Discord and check the plugin says **1.13.1-share**.

It has the same plugin ID as before, so if you already use Message Presets, everything you've saved stays.

<img src="docs/divider.svg" alt="" width="100%">

## ◆ How it stacks

<img src="docs/how-it-stacks.svg" alt="Four layers, bottom to top: the public base, Message Presets 1.0.0; the patch, 1.1 to 1.13.1; the installable ZIP; your phone." width="100%">

The ZIP is the public plugin plus one patch holding everything added since. To check your download is intact, compare it with [`SHA256SUMS`](builds/SHA256SUMS).

<img src="docs/divider.svg" alt="" width="100%">

## ◆ The journey

<img src="docs/journey.svg" alt="Commands after each stage: 4 by version 1.4, 5 by 1.8, 7 by 1.10, 9 in 1.11, 10 in 1.12 and 11 in 1.13." width="100%">

| Versions | What landed | Commands |
|---|---|:---:|
| 1.1 to 1.4 | Private look-ups, rule scans, live watch | 4 |
| 1.5 to 1.8 | `/results` and Keep, spreadsheet export | 5 |
| 1.9 to 1.10 | `/tldr`, then `/tldrsum` with six tones | 7 |
| 1.11 | The bot-farm detector and its ledger | 9 |
| 1.12 | `/find` | 10 |
| 1.13 | `/serverstats` | 11 |

The detail for each version is in [CHANGELOG.md](CHANGELOG.md).

<img src="docs/divider.svg" alt="" width="100%">

## ◆ House rules

- **Private by default.** Results open in a sheet only you can see.
- **Light on requests.** Discord is only asked for more when you tap or run a command, paced, stopping at the first "slow down".
- **No automatic actions on people.** The plugin never jails, kicks or messages anyone.
- **Scan results can be wrong.** They're hints for a person to check, not proof. The rule labels (R1 to R15) may not match your server's rules.

## ◆ What's in the box

| Path | What it holds |
|---|---|
| [`COMMANDS.md`](COMMANDS.md) | Every command and its options |
| [`STATUS.md`](STATUS.md) | What's been tested and what hasn't |
| [`AUDIT.md`](AUDIT.md) | What three audits of `/serverstats` found, and what was fixed |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version |
| [`builds/`](builds) | The ZIP and its checksum |
| [`.claude/skills/`](.claude/skills) | Optional: helps Claude write your own preset commands |

## ◆ Credits

- **Plugin:** Message Presets is made by [dariussbezy](https://github.com/dariussbezy/dariussbezy-Plugins). This is a private, modified version. Please don't share it further.

<p align="center"><sub>Client mods are against Discord's terms. Use at your own risk.</sub></p>
