# Enemies

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

Virus can’t swim, as in real life: it rides the organ’s current, homes in on healthy cells and turns the cells it gets into into factories. Each step is a chance to stop it.

## How an infection spreads

1. **Puff.** Virus comes in through the tube openings at the edge of the screen. Each puff picks one at random and lands on the organ’s rhythm, such as each breath in. The kidney tubule has only one edge opening, so its far end counts too.
2. **Seep.** Between puffs, a virion or two slips in through any opening every 0.7–1.5 s, starting 0.6 s after a puff. They come out of the same wave, so a wave is no bigger; it just arrives spread out. With no safe spot and no quiet moment, waiting at one opening doesn’t work: you have to roam.
3. **Keep up.** Clear the field fast and the virus doesn’t wait for the beat. Once at most 1 virion is left for 0.5 s, the next puff comes in early, at least 1 s after the last one. A new wave starts 1.2 s after the last one is cleared. This keeps a powered-up T cell busy instead of waiting out a 3.6–6 s beat.
4. **Ride the current.** Each puff splits into 2 groups, or 3 in the second half of a stage, that go down different branches toward cells far apart. The current pushes your T cell too.
5. **Latch on.** A virion that reaches a healthy cell latches on and takes a moment to get in. Any hit knocks it off and saves the cell.
6. **Factory.** A cell it gets into becomes a factory that bursts out a swarm every few seconds and hurts the organ. Killing a factory is a killer T cell’s real job and the biggest kill in the game. A wave is clear only once every factory is dead.
7. **Regrow.** A killed cell regrows after 15 seconds, so there is always something left to protect.

![Lungs, bronchioles: a puff arrives through the right-hand opening while one seeped virion comes up the bottom tube](images/enemies-01.jpg)

Lungs, bronchioles. This puff came through the right-hand opening, not the main one on the left, and one virion seeped in at the bottom. Each dark tube end is an opening.

The virus gets tougher every 2 waves: virions and factories gain health, and factory bursts get bigger.

**Camping check.** A bot that parks just inside the main opening and slashes whatever comes near now loses almost the whole organ in all 6 areas tested. With the old single mouth it kept the organ at 100% in 3 of them. A medium bot still clears every stage on its first try, but finishes the lungs with 52–84% lung health instead of 96–100%.

**Kidneys, renal artery.** A mixed Delta and Omicron puff comes down the artery toward your T cell. The purple cell is a factory; its ring counts down to the next burst.

![Kidneys, renal artery: a mixed Delta and Omicron puff and a factory counting down](images/enemies-02.jpg)

## Variants

Alpha is the plain one, Delta is bigger and tougher, and Omicron is small, fast and comes in big numbers. The kidneys bring Delta and Omicron together.

| Variant | First stage | Health | Speed | Touch damage | Latch time | Numbers | Factories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alpha | Lungs | 30 | 45 | 5 | 2.0 s | ×1 | 110 health, a burst every 6.5 s |
| Delta | Heart | 54 | 42 | 7 | 1.7 s | ×0.75 | ×1.4 health, 1 more virion per burst, bursts hurt the organ ×1.4 |
| Omicron | Gut | 16 | 62 | 4 | 1.3 s | ×1.7 | ×0.8 health, 3 more virions per burst, bursts 15% sooner |

Numbers are the starting values; each stage also has its own overall difficulty multiplier.
