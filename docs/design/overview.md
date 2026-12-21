# Fuck COVID design

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

An action game about getting revenge on COVID: you steer a killer T cell and smash the virus up close. All five stages are playable in rough form, from the lungs to the final boss, Long COVID, in the brain. Alpha, Delta and Omicron, backup cells, the vaccine, boosters, power-ups and evolutions are all in, along with some 2020 chaos: a sweary announcer, junk drops and breaking news. Direction agreed with Almond on Dec 17, 2026.

## The feeling

Destroying COVID has to feel deeply satisfying, so the core is you smashing the virus yourself, not watching towers do it.

## Core gameplay

- You steer one killer T cell and fight up close, slashing and dashing through swarms of virus.
- Every kill pops: big splats, screen shake and a combo counter that keeps climbing.
- The kills that feel best are yours.

| Action | Keyboard and mouse | Phone |
| --- | --- | --- |
| Move | WASD | Drag on the left half |
| Slash | Click or J | Slash button; hold to keep slashing |
| Dash strike | Right click or Shift | Dash button, or swipe on the right half |
| Call backup | E | BACKUP button |

## The design in detail

| Tab | What it covers |
| --- | --- |
| [Stages](stages.md) | The 5 stages, their currents and variants, the final boss, the look and tone |
| [Enemies](enemies.md) | How virus spreads, factories, and the variants compared |
| [Power-ups and progression](power-ups.md) | Backup cells, the vaccine and boosters, the power-up and evolution picks, and what carries between stages |
| [Art and UI](art-and-ui.md) | The soft biology art style, the living HUD, the screens, phones and performance |
| [Chaos](chaos.md) | The sweary announcer, 2020 junk drops and breaking news events |

## How we build it

- Talk through the design together before building anything.
- Build in rough playable slices with plain shapes; you play each one, then we add pieces bit by bit. The art comes once the gameplay is in shape (the soft biology restyle, Dec 19).
- Difficulty is tuned with test bots that play like a strong, a medium and a sloppy phone player. They are rough stand-ins, so playtests have the final say.
- The game is one file, index.html, in the repo almondheng/fuck-covid, with a playable preview artifact.

## Dropped

The first tower defense slice felt generic and too passive, so this direction replaces it.
