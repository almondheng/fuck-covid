# Chaos

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

Three layers of 2020 nonsense on top of the fight, to make it unhinged: a sweary announcer, junk drops and breaking news. They don’t change the core loop of slashing virus. Almond picked these three on Dec 20, 2026; the Cytokine Storm idea was left out.

| Feature | When it happens | What it does |
| --- | --- | --- |
| Announcer | Combo milestones, multi-kills, factory kills, getting hurt, a lost combo, backup, area clear | Shouts a sweary line on screen |
| Junk drops | A killed factory (40%, or 20% for a backup cell’s kill), and every 30 combo | A 2020 item you walk over to set off |
| Breaking news | Up to 2 a stage, the first 40–55 s in | A random event, brought in by a news ticker |

## Announcer

- The line punches in big across the middle of the screen, with a hit of sound. There’s no voice: the device’s speech voice sounded robotic, and a synth gibberish babble didn’t land either, so both were dropped on Dec 20.
- Lines have a priority, so a combo line can’t cut off a news or stage-start line.
- Hurt lines come half the time, at most every 7 s, so it doesn’t nag. Multi-kills show from 3 in a row.

| Moment | Lines |
| --- | --- |
| Stage start | LET’S FUCKING GO · FUCK COVID · REVENGE TIME |
| Combo 10, 15, 25, 40 | FUCK YEAH · GET WRECKED · SOCIAL DISTANCE THIS · TWO WEEKS TO FLATTEN YOU |
| Combo 50, 75, 100, 150 | HOLY SHIT · CANCEL 2020 · PANDEMIC CANCELLED · IT’S ALREADY DEAD, STOP |
| Every 50 combo past 150 | ABSOLUTE CARNAGE · WHO HURT YOU · HERD IMMUNITY: YOU · THIS IS FINE · UNPRECEDENTED TIMES |
| Multi-kill (each kill within 0.2 s of the last) | TRIPLE KILL · QUAD KILL · FIVE. FUCKING. KILLS. · MASSACRE (6) · WHAT THE FUCK (8) |
| Factory killed | FACTORY CLOSED · EVICTED · SHUT DOWN, FUCKER · OUT OF BUSINESS · NO MORE COPIES FOR YOU |
| Getting hurt | RUDE · COUGH INTO YOUR ELBOW · THAT’S NOT SIX FEET · OW, FUCK · KEEP YOUR DISTANCE |
| Losing a combo of 15+ | COMBO DIED. LIKE MY 2020 PLANS · AW, SHIT · WELL, THAT SUCKED |
| Backup called | HERE COMES THE CAVALRY · BACKUP, MOTHERFUCKERS · ROLL UP, IMMUNE SYSTEM |
| Area clear | SANITIZED · SPOTLESS · NEXT! · CLEAN AS FUCK |
| Long COVID | THERE YOU ARE, YOU LITTLE SHIT (it comes out) · FUCK OFF, LONG COVID (it dies) |

## Junk drops

Panic-bought junk drops where a factory dies, or on you every 30 combo. It floats for 12 s and is pulled in when you come within 110 px. At most 4 lie around at once. Touch one and it goes off straight away, with its name and what it does in a note.

| Junk | What it does |
| --- | --- |
| Toilet paper | 3 rolls fan out from you and bounce around the organ for 4.5 s. Each roll and the ribbon it unrolls behind it cuts virus (60 damage). |
| Hand sanitizer | A ring sweeps out over the whole screen. It kills every virion but one, which survives labelled “the 0.1%”. It takes 60% off every factory and 6% off Long COVID. |
| Zoom call | The screen splits into a 3x3 call grid for 7 s, with silly names on the tiles. A copy of your T cell sits in each square and slashes any virus that comes into it. |
| Face mask | Every healthy cell gets a little mask for 10 s (they flicker in the last 2 s). Virions bounce off and can’t latch on, any already latched get knocked off, and in the boss fight Long COVID’s seeds can’t take root. The only junk that protects the organ. |

![The gut split into a 3x3 Zoom call grid, a T cell in each tile, with names like Dave (frozen) and The cat, and FUCK YEAH shouted across the middle](images/chaos-01.jpg)

A Zoom call in the gut: nine of you, one per tile, while the announcer shouts the combo.

![A glowing sanitizer ring sweeping across a coronary artery, with 99.9% OF GERMS shouted on screen](images/chaos-02.jpg)

Hand sanitizer: the ring sweeps out from you and kills everything it passes but one.

![A coronary artery where every healthy cell wears a pale blue surgical mask, with virions hovering around them unable to latch on](images/chaos-03.jpg)

Face mask: every healthy cell masked up, and the virus can’t get in.

## Breaking news

A red BREAKING tab and headline slide in at the bottom, over a strip of fake 2020 headlines. Each event happens at most once a stage, at most 2 a stage. No news in the boss fight, before the first wave, while an area’s exit is open, or with more than 60 virions on screen.

| News | What happens | How to play it |
| --- | --- | --- |
| Someone sneezed | The edge where it comes from glows for 2 s. Then a wave of weaker virions (about 24, more in later waves) blasts in from that edge. | Get between the edge and the cells and farm the combo. |
| Super-spreader party | A disco virion (420 health) dances in, cycling colours on the beat with spotlights, spewing 3 virions every 1.4 s. Backup cells only chip at it. | Kill it: +5 combo, 400 points and guaranteed junk. |
| Lockdown | For 6 s the openings are taped shut, so nothing comes in, and the virus slows to about a fifth of its speed. | Clean up. |

![A big disco virion labelled super-spreader with coloured spotlights in the renal artery, and a BREAKING news ticker along the bottom](images/chaos-04.jpg)

A super-spreader party in the kidneys, with the news ticker along the bottom.

![Yellow and black tape across both openings of a coronary artery, a slowed clump of virus, and STAY THE FUCK HOME shouted on screen](images/chaos-05.jpg)

Lockdown: the openings are taped shut and the virus crawls.

## Open questions

- **Performance.** In code the new effects are cheap (about 1 ms a frame all together). But a party, a Zoom call, toilet paper and a lockdown all at once dropped a headless test browser to about 33 fps. Check on a real phone.
- **Balance.** Are the junk drops too frequent at 40%, and are Zoom and sanitizer too strong?
- ~~**Swearing.** Should there be a clean mode for playing around kids?~~
