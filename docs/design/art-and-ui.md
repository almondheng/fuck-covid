# Art and UI

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

The game is drawn as a 3D medical render: glossy, slightly see-through cells under one light from the top left, like a medical illustration. The tissue behind is out of focus and the tubes are sharp and wet. Creatures are 3D and roll as they move. The HUD is part of the scene, and the menus and pick screens use the same look. Built Dec 20, replacing the soft biology style of Dec 19.

## The look

- **Tissue:** packed cells, out of focus, so the play area stands in front. Each organ’s decoration (windpipe rings, heart fibres, gut folds, kidney loops) is part of that relief.
- **Tubes:** sharp, with a rounded wet lip and a deep lumen where mucus drifts.
- **Host cells:** glossy and a little see-through, with the nucleus showing inside and a texture per organ: cilia on airway cells, striations on heart muscle, a brush border on gut and kidney cells. An infected cell has virions budding from its surface. A dead cell is a dark scar that regrows.
- **Virions:** grey balls with club-tipped spikes in the variant’s colour: red Alpha, orange Delta, yellow Omicron.
- **Your T cell:** a green ball with a ruffled veil on its leading edge, a nucleus toward the back and pink perforin granules toward the front, all seen through a glossy skin covered in microvilli. It glows blue once vaccinated.
- **Backup cells:** the macrophage is big and lumpy and reaches forward with a veil; the neutrophil shows a lobed nucleus; the B cell has antibodies standing out; the NK cell is full of granules.
- **Long COVID:** a giant dark virion with lilac spikes and tapering tentacles.
- **Combat effects:** unchanged. Slashes, trails, rings and particles are light, so they glow brighter where they overlap.

![All five stages and the Long COVID fight in the 3D medical render](images/art-and-ui-01.jpg)

Lungs, heart and gut (top); kidneys, the brain and the Long COVID fight (bottom).

Each organ has its own palette:

| Stage | Tissue | Cells |
| --- | --- | --- |
| Lungs | Deep rose | Pink lining cells and alveoli |
| Heart | Dark red | Red vessel and muscle cells |
| Gut | Brown | Peach villi |
| Kidneys | Plum | Pink kidney cells |
| Brain | Blue-violet | Lilac neurons |

## 3D and rolling

Every creature is a real 3D object with its own orientation. The light always comes from the top left, so turning never moves the highlight.

| Creature | How it turns |
| --- | --- |
| Virions | Roll like balls the way they drift, a little slower than true rolling, as if slipping in fluid. A slow tumble when still, a faster wriggle while latched onto a cell. |
| Your T cell | Its veil turns smoothly to face where you aim or move. Its surface rolls a little as it goes. |
| Backup cells | Roll slowly as they travel. The macrophage’s veil faces where it’s heading. |
| Long COVID | Rolls like a virion as it moves. |
| Host cells | Stay put, so they don’t turn. |

How it works: each creature’s body is baked once as a lit ball. Spikes, microvilli, nuclei and granules sit at points on or inside the ball. Each frame those points are turned by the creature’s orientation and drawn in depth order, so the far-side spikes go behind the body and the near ones in front.

![Close-up of the T cell with a macrophage and B cell, lining cells and Long COVID](images/art-and-ui-02.jpg)

Close-up: your T cell with its veil facing forward, a macrophage and a B cell as backup, lining cells behind, and Long COVID.

## Living HUD

Each readout is a small specimen with an italic note under it, in the top left. The area sits top centre, the score top right.

![The living HUD](images/art-and-ui-03.jpg)

*T cell at 55% health, gut, backup charging, vaccine at 60%; the area with its wave pips; score with a 14 combo.*

| Element | Shows | How it reads |
| --- | --- | --- |
| T cell | Your health | A membrane ring around your T cell. It shortens, and turns red below 30%. |
| Organ | Organ health | The organ’s outline fills like a vial. It flashes when low and turns orange in a fever. |
| Backup | Charge | A cell that fills with blue. When full it glows and says “press E” (“tap backup” on touch). |
| Vaccine | Fragments, then strength | A bubble. It counts fragments (“vaccine 2/5”), then fills with its strength against the current variant. |
| Area | Name, waves, current | The area’s name, a pip per wave and a note on the organ’s rhythm. The boss phase hint goes under it. |
| Score | Score and combo | A large number. The combo shows as ×N with a row of beads that drain as it times out, gold from 25. |
| Boss bar | Long COVID’s health | A membrane capsule along the bottom, marked at a third, where exhaustion starts. |
| Banner | New area, evolution picked | Big italic text mid-screen. Hidden while a screen is open. |

Hints are callouts next to the thing they point at: “vaccine bubble · don’t hit it” on a bubble, “kill it for the vaccine” on a spike cell. The power-ups you have are listed in small italic under the specimens.

## Screens

- **Type:** titles in a serif with a soft pink glow, dates and notes in italic serif, body text in sans.
- **Buttons:** membranes. A lit green cell for the way on (“Fuck it”, “Try again”), a faint outline for the rest.
- **Picks:** each option is a specimen icon drawn with the game’s own cells, then its name, what it does and a line of biology. Evolutions are gold, power-ups pink. No boxes: a soft glow marks the option under the pointer or focus. Neither option starts out focused, so nothing looks chosen before you choose, and a key still held from the fight can’t pick one. On a keyboard, Tab or an arrow key steps onto the options, the arrows move between them, and Enter picks.
- **Title:** its own scene plays behind it, with virions drifting past and your T cell.

![Title, power-up pick, evolution pick and stage cleared screens](images/art-and-ui-04.jpg)

*Title and power-up pick (top); evolution pick and stage cleared (bottom).*

## Pause

The fight freezes behind a pause screen in the same look. Built Dec 20.

| Way to pause | Where |
| --- | --- |
| Esc or P | Keyboard. Pressing it again resumes. |
| Pause disc | Touch only: a small membrane disc just left of the score. |
| Leaving the page | Switching apps, locking the phone or changing tab pauses. Coming back waits for you to resume. |

The pause screen names the stage and area, shows organ and T cell health and the wave, and offers:

1. **Resume.**
2. **Restart stage:** starts the stage over, as a loss does. In the brain, from the warm-up.
3. **Quit to title:** the stage starts over too, but campaign progress is kept, so Continue picks up at this stage.

Pausing is off while the evolution pick is open, since that already stops the fight.

The pause screen also has a **Sound: on / off** toggle under the three main buttons. The choice is saved in the browser, so it stays the same next visit.

## Phones

- **Played sideways:** phones play in landscape only (Dec 20). The HUD scales down to 0.6 at most. Touch buttons are membrane discs for slash, dash and backup (backup fills with charge). Both picks fit on one screen.
- **Held upright:** a “Turn your phone sideways” screen covers the game, with a phone outline that turns, and the fight pauses behind it. Turning back leaves you on the pause screen, as leaving the page does.
- **Landscape lock:** on Android, starting or continuing a game goes full screen and locks landscape. iPhone doesn’t let a web page do either, so there the prompt does the job.
- The portrait HUD layout is still in the code, for tablets and desktop windows taller than they are wide.

![iPhone 13 in landscape playing, and the rotate prompt in portrait](images/art-and-ui-05.jpg)

iPhone 13: playing sideways, and the prompt when it’s held upright.

## Performance

Each frame mostly copies cached art. The area’s background is baked once at screen resolution, and each cell’s lit body once per state when the area loads. Spikes and microvilli are the only parts turned every frame: they’re drawn as a few batched shapes per frame rather than one picture each. With more than 40 virions on screen, they switch to a lighter drawing with fewer spikes.

Loading an area used to take 0.3 to 0.6 seconds while it baked the background, and that froze the fade between areas. Since the Dec 21 pass the slow part of the background is built ahead instead (below).

| Test (headless, software GPU, iPhone 13 landscape) | Old shapes | Soft biology | 3D render |
| --- | --- | --- | --- |
| 30 virions | 60 fps | 60 fps | 58–59 fps |
| 100 virions | 60 fps | 60 fps, worst frame 33 ms | 56–58 fps (lighter drawing) |

### Dec 21 performance pass

Profiling (headless Chromium, software rendering, iPhone 13 landscape) found the game logic takes under 1 ms a frame and drawing takes the rest. Most of the drawing cost is filling pixels, so it grows with resolution: dropping from 2× to 1× pixel density roughly halves the frame time.

| Change | What it does | Result |
| --- | --- | --- |
| Adaptive resolution | If play runs below 50 fps, or well below the best rate the device has shown, for 2 seconds in a row, the canvas drops from 2× to 1.5×, then 1×. It doesn’t go back up in that session. A phone in low-power mode (30 Hz) isn’t counted as slow. | Slow CPU (2× throttle), 110 virions: 12 fps at 2×, 17–19 at 1.5×, 21–24 at 1× |
| Backgrounds built ahead | The base (blurred tissue and tubes) doesn’t depend on the random openings, so the next area’s is built a few ms a frame during play, or while the stage card is up. The openings are drawn on top when you arrive. | Area change: a 370–550 ms freeze down to about 55 ms. Stage start: about 750 ms down to about 100 ms |
| Stains baked in | Kill stains are painted once into the background canvas instead of refilled every frame. Up to 160 stay; the oldest 40 are cleared together. | Big swarm: 15.9 to 12.2 ms a frame. Nonstop kills: 47.7 to 39.5 ms |

Tried and dropped: drawing the HUD’s soft shades pre-rendered at full size (no gain). The biggest costs left are the living HUD (about 6 ms a frame in software, spread over many small parts) and the big shout text. Both should be cheaper on a phone’s GPU, which these tests can’t measure, and adaptive resolution covers slow devices. Memory: up to three full-screen canvases (about 4 MB each on a phone, up to about 30 MB each on a large desktop screen).

## Open questions

- [ ] Check the frame rate and the pause when an area loads on a real phone, now that the look is 3D.
- [ ] Fonts vary by device: Iowan Old Style on Apple, Palatino on Windows, Georgia elsewhere. The single file can’t bundle a font. Is that OK?
- [ ] Small calls made without asking, to confirm or undo:
  - The vaccine shows as a bubble specimen instead of a text line.
  - The “N infected cells” line is gone; factories show on the field.
  - Hints moved from a line under the HUD into callouts next to their object.
  - The bubble’s floating “don’t hit it” text and its callout became one callout.
