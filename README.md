# Iridium's Auto-Cards

IridiumWolf's personal build of [Auto-Cards](https://github.com/LewdLeah/Auto-Cards) by **LewdLeah**, an AI Dungeon script that writes and updates plot-relevant story cards while you play.

All credit for the script goes to LewdLeah. For the full documentation, or the stock experience, see the [original](https://github.com/LewdLeah/Auto-Cards).

## What's different

Based on the original library as last updated on 2026-01-12.

| Default setting | Original | This build |
|---|---|---|
| Auto-Cards enabled at the start | off | on |
| "Configure Auto-Cards" card pinned to the top | yes | no |
| Turns between automatic cards | 28 | 9999 (cards are made on request) |
| Maximum generated entry length | 600 | 450 |
| New cards update their own memory | yes | no |
| Memory size before it is summarized | 3200 | 2750 |
| Ban titles found in the opening | yes | no |

You can still change these in game from the "Configure Auto-Cards" story card.

- Generated cards have the type **Autocard**, and the script's own cards have the type **Script Config**. The original uses "class" for both.
- "persian" is no longer on the list of words that can't become a card title (a fix for Pokémon scenarios).

## Usage

Type `/ac Your Title` as an action to make a card. To bring back automatic cards, lower the cooldown in the "Configure Auto-Cards" card.

## Install

1. Open the [AI Dungeon website](https://aidungeon.com/) on a computer and edit your scenario.
2. In the **Details** tab, scroll down to **Scripting**, turn on **Scripts Enabled** and select **Edit Scripts**.
3. Replace everything in each tab with the matching file:

| Tab | File |
|---|---|
| Library | [src/library.js](src/library.js) |
| Input | [src/input.js](src/input.js) |
| Context | [src/context.js](src/context.js) |
| Output | [src/output.js](src/output.js) |

4. Save.

The `examples` folder is LewdLeah's and is unchanged.

## License

[MIT](LICENSE). Original script © LewdLeah, modifications © IridiumWolf.
