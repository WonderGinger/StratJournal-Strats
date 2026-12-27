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
        preview.png or .jpg            optional: a screenshot
        experiment.csv                 optional: Frame Checker results
        experiment_durations.csv       optional: Frame Checker durations
```

Use lowercase letters, digits, `-`, `_` and `.`, no spaces. Use the main room's code in the
beginning so strats in the same room stay near each other. Folders starting with `.` or `_` are skipped

## Working on a strat

### Getting started
Copy the path to where you cloned this repo to your clipboard and import it using the button in Mod Options → Strat Journal → Add Folder from Clipboard.

**Author Mode** will turn on and the folder will act as a working copy. The journal reads it whenever it opens,
and strat loading from that folder will take priority. Author mode can be disabled at any time to stop
showing the working copy (Mod Options → Strat Journal).

### Writing a Journal entry

1. Create a new strat entry by creating a folder that contains a .tas file
2. Add the `@Strat` annotation anywhere for the journal to detect it
3. Draw the rest of the owl
4. Open a pull request for peer review

An example strat will be shown in Author Mode that shows basic usage for many of the annotations.

There is a syntax checker built in to the editor that will notify you of mistakes when the strat is viewed.

### Strat requirements: 
1. An `@Strat` annotation
2. A **console load** command
3. A room - either via `@Room` or a room label (ctrl+r in Studio)
4. Its own folder, see **Structure and Names**
5. Passes CI

If credit is impossible to attribute or the date is unknown, leave the annotation out (after doing your due diligence, of course)

## Annotations

In general, annotations begin at the next input line below it. Sometimes to achieve a desired effect, you may have to split a long input such as `80,R,J` into multiple parts, e.g. `25,R,J`, followed by an annotation, followed by `55,R,J`.

`\n` is supported for most text displayed during playback


### Metadata
Stuff shown on the journal page, all are optional except Strat and Checkpoint but encouraged. Room may be required when the correct room is ambiguous

| Line | Value | Notes |
|---|---|---|
| `# @Strat` | an optional name | Required for the strat to be listed in the journal |
| `# @Checkpoint` | a checkpoint's name as the game shows it: `Old Trail` | Must match the English definition e.g. 'Unravelling', 'Start' instead of '0m' |
| `# @Category` | one or more, comma-separated: `Any%, All Red Berries` | Optional relevant fullgame categories |
| `# @Room` | a room's debug name: `c-09` (or `lvl_c-09`) | Detected automatically if the tas file has exactly one room label |
| `# @Tags` | one or more, comma-separated: `cb, skip, spicy` | For searching |
| `# @Credit` | one or more names, comma-separated | Research may have to be done for very old strats |
| `# @Date` | `yyyy-MM-dd`, `yyyy-MM` or `yyyy` | When the strat was found or documented. Searchable in-game with `after:2026-06` and `before:2027` |
| `# @Note` | text | Shown on the strat's page. Each `Note` line is a line of its own. |

### On screen

These draw while the strat plays.

Each of the below annotations can use `side`:
`side=` defines where the text should draw - `above` (default), `below`, `left` or `right` of the target


| Line | Arguments | Draws | Default duration |
|---|---|---|---|
| `# @Text` | the text | A caption. `at=` places it: `top` (default), `bottom`, `center`, or `player` (next to Madeline, following her). `x=` or `y=` offset the text by the given value of in-game pixels. if `player` is given, `side` targets the player. | 60 frames |
| `# @Marker` | `x, y` and an optional label | A dot, a short line, and a label. The label can also be given as `label=` | to the end |
| `# @Zone` | `left, top, right, bottom` and an optional label | A rectangle in the room, with the label. The label can also be given as `label=` | to the end |
| `# @Check` | text | Like a Zone but the rectangle is the Frame Checker variable's boxes | max(line, 30)  |

Use CelesteTAS's info HUD to figure out coordinates. 

***Tip***: select a rectangle with the info HUD cursor to copy a rectangle to your clipboard


### Timing options

For `Text`, `Marker`, `Zone` and `Check`.

| Option | Shows the annotation |
|---|---|
| `for=N` | for N frames |
| `for=line` | while the input line below it lasts |
| `until=name` | until a later section, label or comment with that name: `until=Landing` stops at `# @Section, Landing` or `#Landing`. Case sensitive |
| `until=end` | until the strat ends |
| `lead=N` | N frames early, as a cue before the input is due (combines with the others) |

`for` and `until` are exclusive

### Playback

| Line | Arguments | What it does |
|---|---|---|
| `# @Section` | a name | Shows at the top of the screen, and the playback bar will mark where the section starts |
| `# @Speed` | a number above 0 and below 5 e.g. `0.25` | Plays the lines below it at that speed, until the next `Speed` line (`# @Speed, 1` to restore normal speed)|
| `# @Pause` | seconds (up to 60), then optional text | Stops before the line below it for that long, with "Paused", a filling bar and the text |

"Auto timing" can be disabled on the playback HUD, meaning a file's speed controls won't take effect.

Playback speed changes will only take effect when viewing from the Journal, not during normal CelesteTAS playback.

## Frame Checker

If `experiment.csv` from a Frame Checker experiment is included and matches with the strat .tas, then the Frame Checker overlay will be displayed when viewing a strat entry. For strats that benefit from knowing the frame data either intuitively or visually, it's encouraged to include a Frame Checker experiment.

Frame Checker lines (`# range: 13..14`, `# until: …`, `# fail: …`,
`# timeout: …`) test which frames an input works on. See [Frame Checker documentation](https://gamebanana.com/mods/703842) for
how to write them. A `@Check` above the same input line displays custom text:

```
# @Check, "last 2f of extension", side=below
# range: 13..14
  13,R,Z
```

If `experiment_durations.csv` is also included, then each variation of the strat will be viewable.

## License

The strats are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit this repo and the people named in the strat's file.
