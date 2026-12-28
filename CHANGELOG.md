# Changelog

## 2.0.1 (2026-12-28)

- In the desktop app and VS Code, pressing Release in the Box no longer jumps the panel to the top. The press swaps the card's buttons, and the app, finding the pressed one gone, went to the tabs. A card's buttons now keep their identity through a press, so Release, Keep and Switch leave the panel where it is.

## 2.0.0 (2026-12-27)

- **The command is now `/pokebuddy`, not `/buddy`.** Claude Code has a `/buddy` command of its own for its pets, and the two clashed. Every sub-command works as before under the new name: `/pokebuddy box`, `/pokebuddy feed` and so on. Your Pokémon, box and settings are untouched. `/buddy` no longer reaches this mod.
- DEBUGGING grows now. A failing check was only noticed when it was the whole command, and Claude nearly always runs them as `cd app && npm test 2>&1 | tail -20`, so no failure was recorded and no fix counted: the skill, its Thunder Stones and its wild Pokémon stayed at zero. When the exit code can't tell, the summary the check prints now does ("2 failed", "BUILD SUCCESSFUL"), for the common test runners, Gradle, Maven, Cargo, Go, tsc and ESLint. The output is read on the spot and never saved. Checks run through `nice`, `timeout` or `rtk` count too, and so do Gradle tasks such as `jvmTest`. Past fixes can't be credited, because their failures were never saved.

## 1.5.7 (2026-12-03)

- In the desktop app and VS Code, the Box's buttons were invisible: the app draws its buttons in white on a clear fill, and the cards and header are white. Switch and Release now sit under each card on the green wall, and ◀ ▶ and Sort in a row under the header. The Buddy tab's Compact view, Mute and a fed Feed were invisible on its light screen the same way; its buttons now sit over the screen.

- A click in the Box tab no longer risks releasing or switching the wrong Pokémon. A slow redraw could leave a click on a card that had since moved, or on a release question no longer showing. Each button is now tied to its Pokémon and checked against the box before it acts: if that Pokémon has moved, nothing happens and the panel says the box changed. "Make buddy" is now "Switch", as the command is, in the terminal too.
- `/buddy switch` names who went to the box: "Pikachu is your buddy now. Geodude went to the box."
- The Box tab in the desktop app and VS Code is easier to click through:
  - What a click did now shows under the box's header, in sight of the cards, instead of below them all. Turning the page clears it.
  - ◀ ▶ sit above and below the cards, and they go round: past the last page is the first.
  - Three cards fit in a row where two did, so a page is four rows, not six.
  - **Sort by No.** in the header shows the box in Pokédex order, so duplicates sit side by side, the highest level of each first; **Sort by catch** goes back. Only the order on screen changes: the box and the numbers `/buddy switch` counts by stay as they are.
  - Release is no longer dimmed, so it no longer looks disabled. Its question still comes before anything is let go.

## 1.5.6 (2026-12-03)

- The Box tab in the desktop app and VS Code now shows a page at a time: your buddy and 11 Pokémon from the box, with ◀ ▶ over the cards to turn it. It drew the whole box at once, every Pokémon with its sprite, so a box of 139 made each redraw 1.5 MB: a typed `/buddy box` took a long time to show, and clicks on the tabs and buttons did nothing. A page of that box is about 145 KB, and the clicks work again. `/buddy box` opens on the first page, and the terminal's list, which has no sprites, is unchanged.

## 1.5.5 (2026-11-19)

- Skills no longer max out halfway through the game. Each was the square root of its EXP, so 9,801 EXP of one kind of work reached 99, a fraction of what level 30 takes, and most skills of a level-50 Pokémon sat at 99. Now each is the cube root, the curve levels climb, so 99 takes about 970,000 EXP of one kind of work. Existing skills drop to match (a 99 from 50,000 EXP is now 36), and so do their EXP bonus and their pull on wild Pokémon. No EXP is lost.

## 1.5.4 (2026-10-24)

- `/buddy box` and `/buddy dex` now open the panel on the Box and Pokédex tabs, and `/buddy dex pikachu` opens that entry when you've caught it. The desktop app currently ignores clicks on the panel's buttons, so the tabs can't be switched there; typing reaches each one meanwhile. A Pokémon you haven't caught, and a session with nowhere to draw the panel, still get the text reply.

## 1.5.3 (2026-10-24)

- The /buddy panel now fits a narrow window in the desktop app. In a docked pane the Buddy tab ran off the right edge, cutting off the level, the type badges, the EXP line and the skill bars. Now the facts move under the sprite when they don't fit beside it. The bag's stones wrap in their own column, and the next-stone list goes under its label. The list is laid out in columns, so its counts line up in the app's font. The Pokédex's second column of names moves under the first, and on the Help tab each description goes under its command. In the terminal the panel looks the same at normal widths, and in a narrow one the next-stone list now sits under its label too.

## 1.5.2 (2026-10-17)

- In the desktop app and VS Code your buddy's art now always shows above the prompt, with its bubble beside it. 1.5.1 lifted only one of the band's terminal limits, so a tall Pokémon such as Gyarados could still drop to the one-line view: the art also had to fit the band's rows and leave room for the bubble beside it, both measured in terminal cells. The app draws the art as an image, so none of these limits apply there now, as with piposh-buddy's band. The terminal is unchanged.

## 1.5.1 (2026-10-17)

- In the desktop app and VS Code your buddy's art no longer drops to the one-line view in a shorter window. The band gave way to the line when its full view was taller than half the window, measured in terminal rows, so a taller Pokémon such as Gyarados lost its art where Magikarp had fit. The app draws the art as an image, so that limit now applies only in the terminal.

## 1.5.0 (2026-10-15)

- Each Pokémon now has its own skills and Lifetime EXP. They used to belong to the save, so switching gave the new buddy the old one's skill bars and kept only its level. A switch now swaps them along with the level, and a new catch starts with none. Past skill EXP can't be split between Pokémon, so your current buddy keeps all of it and the Pokémon already in your box start at zero.
- Skills now do something. Each adds half its value, in percent, to the EXP of its own work: DEBUGGING 30 is +15% EXP from fixed checks, 99 about +50%. Feeding gets no bonus. Each also makes wild Pokémon of its types likelier, by 4% a point: DEBUGGING Bug and Poison, SHIPPING Water and Flying, HACKING Electric and Ghost, FOCUS Psychic and Fighting, TINKERING Fire, Rock and Ground, WISDOM Dragon and Grass. The active Pokémon's skills count, so who you train shapes what you catch. `/buddy stats` shows each skill's effect.

## 1.4.3 (2026-10-13)

- Another buddy above the prompt no longer hides yours, or yours it. Pokebuddy draws its band and keeps whatever another mod (such as piposh-buddy) draws there, under it, so both show at once.

## 1.4.2 (2026-10-12)

- Your buddy's speech no longer stops mid-word. A line too long for the bubble used to be cut at 80 characters wherever that fell (`Let's see if you ca`); now it ends on the last whole sentence that fits, or on a whole word and an ellipsis. The speech model is also asked to stay under 70 characters.

## 1.4.1 (2026-10-12)

- The idle animations are gone: the app draws each Pokémon's still icon again, as in 1.3.0, and the Mystery Dungeon sprites and their data are removed. The summary-screen Buddy tab, the stone lines and icons, and the box cards that line up all stay; each card seats the icon in the same square.

## 1.4.0 (2026-10-12)

- In the desktop app and VS Code your Pokémon idles: its Pokémon Mystery Dungeon idle animation plays wherever the app draws it (above the prompt, the Buddy tab, the box and the Pokédex), breathing, flapping or flickering as it does in the games, and now and then it turns to look the other way. Each one starts at its own point, so a box of them does not move as one. A tall Pokémon is drawn at a smaller scale so it fits, and every box card seats its sprite in the same square, so the cards' names and buttons line up whatever is in the box. The terminal keeps the still icon. The sprites are from PMDCollab SpriteCollab under CC BY-NC 4.0, credited in `SPRITE-CREDITS.md`.
- The Buddy tab in the app is a Game Boy summary screen: the Pokédex's cream screen, the sprite framed, its number and type badges. The level and personality no longer run together (`Lv 11cheerful`).
- Next stones are a line each with an icon per stone, and the bag shows the icons too: a crescent, a flame, a drop, a bolt and a leaf in the app, a ◆ in the stone's colour in the terminal.

## 1.3.0 (2026-10-12)

- In the desktop app and the VS Code extension the `/buddy` panel's Pokédex looks like the device: a red case with the big blue lens and three lights, the list on a cream screen with a Poké Ball by each one caught and every row the same height. Click a caught name to open its entry, or, as on the Game Boy, ▲ and ▼ move a ▶ cursor between the ones you have caught (across pages too), Data opens its entry and ◀ ▶ turn the page, and each entry's sprite framed with its type as a coloured badge. The Box tab is a PC box: a card for each Pokémon with its sprite on a green wallpaper, your buddy's first. The terminal and the phone keep the list layout. The README shows both.

## 1.2.2 (2026-10-12)

- Commits, pushes and PRs count when Claude chains them with other commands. A command like `git commit -m x && git push | tail -3; git log` used to earn nothing, because its exit code belongs to the last part; now the lines git and gh print only on success (`[main 1a2b3c4] …`, `abc..def  main -> main`, the new PR's URL) prove them. Quiet runs (`-q`) print no proof and still count only when the exit code can vouch for them. A failed commit, a push with nothing to send and a PR that already exists still earn nothing.

## 1.2.1 (2026-10-11)

- The `/buddy` panel fits the terminal. In a narrow docked pane the skill bars go under the sprite instead of wrapping beside it, and the box's buttons go under each name. In a short inline pane the Feed, view and Mute buttons come right after the skills, so they are not cut off. The panel also asks for a wider dock, though a width you set yourself still wins.
- The Pokédex tab looks like the Game Boy one: all 151 by number, two columns per page with Prev and Next, ◓ and the name on the ones you have caught and `----------` on the rest. Picking one opens its entry: sprite, number, type, height, weight and text.
- Tabs and buttons show their keys (`1: Buddy`, `f: Feed`) in the terminal. Feed shows "Fed today" once you have fed, stone progress says what counts toward each stone, and a stone you can use has its Use button next to it in the bag.
- The Commands tab is now Help, a list of the typed commands. A mistyped `/buddy` command says it is not a command before the help, and `/buddy` always opens on the Buddy tab.
- The mute key is now `m` instead of `s`, and Stop evolving is on `b`.
- Releasing a Pokémon asks for confirmation on its own row, not at the bottom of the list.
- `/buddy stats` lists stone progress one stone per line.

## 1.2.0 (2026-10-11)

- `/buddy` opens a panel instead of printing text: your Pokémon with its sprite, EXP and skills, your box, the Pokédex and every command as a button, in tabs. Esc closes it. `-p` runs still get text, and a mistyped command opens the Commands tab.
- Catch more Pokémon: wild ones turn up at random as you work (a 1 in 5 chance for each fixed check, 1 in 10 for each commit, 3 in 100 for any turn of tool work, an even chance for a session judged 80 or more) and on every 7th day of a feed streak, at most 3 a day, and join your box.
- `/buddy box`, `/buddy switch <number or name>` and `/buddy release <number> confirm`. Only the active Pokémon earns EXP; skills, stones and the feed streak are yours.
- `/buddy dex` and the Pokédex tab show how many of the 151 you have caught.
- Saves from earlier versions load as they are, with an empty box.

## 1.1.0 (2026-10-11)

- New Pokémon start at level 1 instead of 5. Existing buddies keep their level.
- The terminal draws the skills beside the bubble too, when it is wide enough (about 100 columns).
- In the desktop app the EXP and skill bars use one glyph, so every step is the same width there.
- Removed `/buddy export`, `/buddy import`, `/buddy restore` and `/buddy reset`; they now show the help. A save that cannot be read is kept aside in the store and a new Pokémon appears in its place, instead of the buddy stopping until you run a command.
- The README says how to update without losing your buddy: `claude plugin update`, not uninstall and reinstall, which deletes the save.

## 1.0.2 (2026-10-11)

- The Claude desktop app and the editor count as a person watching: the buddy now speaks, earns EXP, logs turns and judges past sessions there. They host the session through the SDK, so it used to be treated like a headless `-p` run.
- Skills earned from real work: DEBUGGING (checks turned green), SHIPPING (commits, pushes, PRs), HACKING (tool calls), FOCUS (prompts, active time), TINKERING (config edits) and WISDOM (session judge), each 0 to 99. `/buddy stats` lists them with the EXP behind each, in place of the old EXP-by-source list, and the desktop app draws them as bars beside the sprite.

## 1.0.1 (2026-10-11)

- The sprite draws as crisp pixel art (SVG) in the Claude desktop app, the editor and mobile, instead of half-block text that broke up there.

## 1.0.0 (2026-10-11)

First public release.

- A Gen 1 Pokémon above your Claude Code prompt, rolled once per Claude Code config folder, with shinies and rare legendaries, and a welcome toast on the first roll.
- EXP from prompts, tool use, commits, pushes and PRs, fixed checks, config edits, a daily Rare Candy and a per-session score, with per-turn caps. Empty commits and pushes with nothing to send earn nothing.
- Sessions are scored only after they have ended, at the next session start.
- Level, stone and trade evolutions, with the stones earned from coding milestones. A level evolution can be stopped for about 10 seconds, and a big level jump chains evolutions.
- A speech bubble that reacts to each turn. `facts` mode sends counts, short check names such as `npm test` and config file names, never paths, flags or prompt text; `/buddy quiet` stops every model call.
- Save export and import, a backup slot, restore, a guarded once-a-day reset, and clear recovery advice for a damaged save. Imports must be internally consistent.
- The shipped plugin is `plugin/` only; the build workspace never reaches an install.
- On a short terminal the full view gives way to the one-line view.
