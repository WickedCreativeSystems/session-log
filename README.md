# Session Log

A quick log for tabletop sessions in Obsidian. Type what just happened and it lands in your session note with the time, tags and links, so the recap is written by the end of the night.

![Session Log in a session note, with the note's text beside it](docs/demo.png)

**Try it in your browser** before installing: https://bulkhead.bananafest-destiny.com/press/session-log/ runs the real plugin code over a sample session note, together with Quick Initiative.

## Start a log

Put a `session-log` block in your session note:

````
## Log

```session-log
```
````

In reading view (or live preview) the block becomes a box. Type a line and press Enter:

```
- 19:10 Met [[Old Wenna]], the miller's wife #npc
```

Each entry goes at the end of the list under the block. It is an ordinary Markdown list, so `[[links]]` show up as backlinks on the linked note and `#tags` show up in tag search. Click a quick tag under the box to add it to the next entry; the number on each tag counts this session's entries with it.

## Commands

| Command | What it does |
| --- | --- |
| Add log entry | opens the same box from anywhere. Give it a hotkey and you can log without leaving the map or the statblock you are reading |
| New session note | makes `Session 13` in your session folder, with today's date, a link to `Session 12`, and a log ready to go |
| Insert log block | puts a `session-log` block at the cursor |

**Add log entry** writes to the open note if it has a log, otherwise to the last log you used.

## Fights

With [Quick Initiative](https://github.com/walkertbrown/quick-initiative) installed, fights log themselves:

```
- 20:14 Fight started: Aria, Borin, Goblin ×3, Bugbear
- 20:15 Bugbear takes 9 (18/27)
- 20:16 Borin is poisoned
- 20:17 Round 2
- 20:19 Goblin 1 is down (round 2)
- 20:22 Aria heals 7 (31/31)
- 20:31 Fight over after 4 rounds. Down: Goblin ×3
```

Every hit and heal is noted with the hit points left, and conditions going on and off. Turn off **Log the whole fight** in settings and only the start, who goes down, and the end are noted.

A fight in the session note goes into its log. A fight in another note (a dungeon room, say) goes into the last log you used. Turn this off in settings.

## Rolls

With [Dice Tray](https://github.com/walkertbrown/dice-tray) installed, a roll you click goes into the log with the dice it showed:

```
- 20:16 Rolled 1d20 + dex -> [17] + 3 -> 20
- 20:17 Rolled [[Encounters#Forest]]: Wolves
```

Rolls go where fights go: the log in the same note, or the last log you used. Turn this off in settings.

## Clocks

With [Tabletop Clocks](https://github.com/walkertbrown/tabletop-clocks) installed, every clock you tick goes into the log too:

```
- 21:02 The watch closes in: 3/6
- 21:15 The watch closes in: full (6/6)
- 21:40 [[The Red Hand]]: back to 2/8
```

They go where fights and rolls go. Turn this off in settings.

## Settings

- **Quick tags**: the tags under the box, separated by commas. Default `npc, loot, quest, clue, place`.
- **Add the time** and **24-hour clock**: `20:14`, `8:14pm`, or no time at all.
- **Log fights**, **Log the whole fight**, **Log rolls** and **Log clocks**: on by default.
- **Session folder**: where **New session note** puts notes. Default `Sessions`.

## Privacy

Session Log does not use the network, has no accounts, collects nothing and sends nothing. It only adds lines under the `session-log` block, and makes notes when you run **New session note**.

## Install

From Obsidian: open Settings → Community plugins. A new vault starts in Restricted mode, with no Browse button: press **Exit Restricted mode** (not **Turn on and reload**, which turns Restricted mode back on). Then press **Browse**, search "Session Log", press **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from [the latest release](https://github.com/WickedCreativeSystems/session-log/releases/latest) into `<your vault>/.obsidian/plugins/session-log/`. Make the `plugins` and `session-log` folders if they aren't there. `.obsidian` is a hidden folder, so turn on hidden files in your file manager to see it. Then open Settings → Community plugins, press **Exit Restricted mode** if it shows, press the reload button (the circular-arrow icon) next to Installed plugins, and switch Session Log on.

## Also from this maker

- [Mapsmith](https://github.com/walkertbrown/mapsmith): towns, dungeons and ships drawn from a seed right in your note, with numbered places you can click for a name, a hook and a note. Press **Explore** to walk a dungeon room by room. Free, with a $6 Pro save that brings any map into Foundry, Atlas VTT or Roll20 with its walls and doors (walls in Roll20 need a paid Roll20 plan).
- [Quick Initiative](https://github.com/walkertbrown/quick-initiative): an initiative tracker that keeps the fight as plain text in your note and reads Fantasy Statblocks creature notes.
- [Dice Tray](https://github.com/walkertbrown/dice-tray): rolls dice, random tables and note sections inline, and reads Dice Roller's `dice:` syntax.
- [Encounter Builder](https://github.com/walkertbrown/encounter-builder): plan fights against the 5E XP budget, then start them in Quick Initiative.
- [Tabletop Clocks](https://github.com/walkertbrown/tabletop-clocks): segmented clocks for danger, plans and factions, ticked with a click and kept as text in the note.

## Source

https://github.com/walkertbrown/session-log

## On your players' phones

[DM Screen](https://github.com/walkertbrown/dm-screen), from the same maker, puts the table on your players' phones: the turn order, the battle map, the clocks and the rolls. They open a link or a QR code in any phone browser, with nothing to install. DM Screen is paid ($12 once, [on itch.io](https://bulkhead.bananafest-destiny.com/go/dm-screen/session-log-readme)) with a free one-hour trial. Session Log stays free.

## Playing alone

[Solo Oracle](https://github.com/walkertbrown/solo-oracle), from the same maker, is for games with no GM: ask it yes or no, frame scenes, keep threads and people, and roll on your own tables, with every answer written into the note. It's free.

## Build

```
npm install
npm test
npm run build
```

MIT licensed.

## All four paid tools for $20

[The Tabletop Toolkit](https://bulkhead.bananafest-destiny.com/go/bundle/session-log) on itch has DM Screen, Mapsmith Pro, Solo Oracle Pro and Bulkhead (a starship deck-plan maker). Bought one by one they cost $36. Together they are $20 until 1 January.

The plugin's settings tab shows the same link, as one fixed line at the bottom. It is part of the plugin, loads nothing from the internet, and only opens the page if you click it (the click goes through our site, which counts it).
