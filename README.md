# StratJournal-Strats

A standalone strat journal repo with just the strats.
Once the journal is built up with modern strats, the model will be for a contributor
to open a pull request to add a strat, and it will be reviewed to gain confidence in the strat's quality.


## Structure and Names

```
strats/
  4a/
    old-trail/
      c-09_second-blockless/           any name, inconsequential but follow the name convention below
        c-09_second-blockless.tas
        experiment.csv                 optional: Frame Checker results
        preview.png or .jpg            optional: a screenshot
```

Use lowercase letters, digits, `-`, `_` and `.`, no spaces. Use the main room's code in the
beginning so strats in the same room stay near each other.

## Working on a strat

Copy the path to where you cloned this repo to your clipboard and import it using the button in Mod Options → Strat Journal → Add Folder from Clipboard.
**Author Mode** will turn on and the folder will act as a working copy. The journal reads it whenever it opens,
and strat loading from that folder will take priority. Author mode can be disabled at any time to stop
showing the working copy (Mod Options → Strat Journal).

1. Create a new strat entry by creating a folder that contains a .tas file
2. Add the # @Strat annotation anywhere for the journal to detect it
3. Draw the rest of the owl
4. Open a pull request for peer review

An example strat will be shown in Author Mode that shows basic usage for many of the annotations.

## Annotations

### Metadata
Stuff shown on the journal page, all are optional except Strat and Checkpoint but encouraged. Room may be required when the correct room is ambiguous

| Line | Value | Notes |
|---|---|---|
| `# @Strat` | an optional name | Required for the strat to be listed in the journal |
| `# @Checkpoint` | a checkpoint's name as the game shows it: `Old Trail` | Must match the English definition e.g. 'Unravelling', 'Start' instead of '0m' |
| `# @Category` | one or more, comma-separated: `Any%, All Red Berries` | Optional relevant fullgame categories |
| `# @Room` | a room's debug name: `c-09` (or `lvl_c-09`) | Detected automatically if the tas file has only one room label |
| `# @Tags` | one or more, comma-separated: `cb, skip, spicy` | For searching |
| `# @Credit` | one or more names, comma-separated | Research may have to be done for very old strats |
| `# @Date` | `yyyy-MM-dd`, `yyyy-MM` or `yyyy` | When the strat was found or documented. Searchable in-game with `after:2026-06` and `before:2027` |
| `# @Note` | text | Shown on the strat's page. Each `Note` line is a line of its own. |

### On screen

These draw while the strat plays

| Kind | Arguments | Draws | Shown by default |
|---|---|---|---|
| `Text` | the text | A caption. `at=` places it: `top` (the default), `bottom`, `center`, or `player` (next to Madeline, following her). | 60 frames |
| `Marker` | `x, y` and an optional label | A dot, a short line, and a label. The label can also be given as `label=`. `side=` puts the line and label `above` (default), `below`, `left` or `right` of the dot | to the end |
| `Zone` | `left, top, right, bottom` and an optional label | A rectangle in the room, with the label. The label can also be given as `label=`. `side=` puts the label outside the middle of the `above` (the default), `below`, `left` or `right` edge. | to the end |
| `Check` | text | Like a Zone but the rectangle is the Frame Checker variable's boxes. `side=` works the same way as Zone | max(line, 30)  |

Use CelesteTAS's info HUD to figure out coordinates. 
*Tip*: select a rectangle with the info HUD cursor to copy a rectangle to your clipboard


### Timing options

For `Text`, `Marker`, `Zone` and `Check`.

| Option | Shows the annotation |
|---|---|
| `for=N` | for N frames |
| `for=line` | while the input line below it lasts |
| `until=name` | until a later section, label or comment with that name: `until=Landing` stops at `# @Section, Landing` or `#Landing` |
| `until=end` | until the strat ends |
| `lead=N` | N frames early, as a cue before the input is due (combines with the others) |

`for` and `until` are exclusive

### Playback

| Line | Arguments | What it does |
|---|---|---|
| `# @Section` | a name | Starts a part of the strat. Its name shows at the top while it plays, and the strat's page has a **Watch From** for each section |
| `# @Speed` | a number above 0 and below 5 e.g. `0.25` | Plays the lines below it at that speed, until the next `Speed` line (`# @Speed, 1` to restore normal speed)|
| `# @Pause` | seconds (up to 60), then optional text | Stops before the line below it for that long, with "Paused", a filling bar and the text |

"Auto timing" can be disabled on the playback HUD, meaning a file's speed controls won't take effect

## Showing Frame Checker checks

Frame Checker lines (`# range: 13..14`, `# until: …`, `# fail: …`,
`# timeout: …`) test which frames an input works on. See [Frame Checker documentation](https://gamebanana.com/mods/703842) for
how to write them. A `# @Check` above the same input line displays custom text:

```
# @Check, "Last 2f of extension", sde=below
# range: 13..14
  13,R,Z
```
