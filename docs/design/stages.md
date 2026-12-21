# Stages

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

The campaign runs through 5 stages, from December 2020 to May 2023. Each is an organ COVID reaches in severe cases, with its own current and variant. The first four each add one backup cell; the fifth, the brain, is the final boss.

| # | Stage | Story date | Variant | Areas | Current | New backup |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Lungs | Dec 2020 | Alpha | Windpipe, bronchi, bronchioles, alveoli | A puff on every breath in; breathing out pushes back. Strong in the windpipe, still in the alveoli | Macrophage |
| 2 | Heart | July 2021 | Delta | Coronary artery, capillaries, heart muscle | A surge on every heartbeat; blood keeps flowing forward between beats | Neutrophils |
| 3 | Gut | Dec 2021 | Omicron | Small intestine, villi, crypts | Slow waves of gut movement slosh everything back and forth | B cell |
| 4 | Kidneys | Spring 2022 | Delta and Omicron | Renal artery, glomerulus, tubule | A steady filtered flow | NK cell |
| 5 | Brain | May 2023 | Alpha, Delta and Omicron | Blood–brain barrier, cortex | A slow pulse of brain fluid; brain fog hides virus | None (final boss) |

The story dates follow when each variant was big. Every area has 2 waves, so the lungs have 8 and the heart, gut and kidneys 6. The brain has 2 warm-up waves at the blood–brain barrier, then the boss fight in the cortex. When an area is clear, your T cell’s health refills and a passage opens into the next one. Its health doesn’t regenerate on its own: it refills only at each stage start, at each area clear, and in the boss fight when Long COVID comes out of hiding and when it relapses.

## Final boss

The final boss is Long COVID, fought in the brain after a 2-wave warm-up (built Dec 18, reworked Dec 20). It fights in 3 phases while virus keeps coming through the cortex’s 4 openings the whole time. You cut it off from the brain, live through its symptoms, then finish it when it relapses. Once it comes out, the fight takes about 2 minutes.

### Phases

| Phase | Starts when | What Long COVID does | How you beat it |
| --- | --- | --- | --- |
| 1. Hiding | You enter the cortex | Hides in 3 reservoir cells: tough factories (480 health) that leak small bursts. A reservoir burst costs the brain 15% of a normal one. | Kill all 3. The last one cracks open and Long COVID comes out where it stood. |
| 2. Symptoms | The last reservoir dies | 12,500 health, drifts at 30 px/s. Plugs 4 tendrils (200 health each) into neurons; each drains 0.06 brain health a second. Throws a symptom every few seconds (below). Every 9 s a lash: a warning line for 1 s, then 14 damage along it. Every 16 s, 2 seeds at healthy neurons. Touching it costs 4 and knocks you back. | Slash or dash through its tendrils; a cut one regrows after 8 s, so cut them fast. Cut all 4 and it collapses for 4 s, taking 50% more damage, then regrows them. Step aside or dash through the lash. Cut seeds off before they take root. |
| 3. Relapse | Its health hits zero | Splits into 3 copies (2,800 health each) that move at 85 px/s. Each has 1 tendril (140 health) and 1 symptom, and the copies take turns with their symptoms. One of them lashes every 7 s; 2 seeds come every 14 s. | Kill all 3. Cut a copy’s tendril and it’s down for 2.5 s, taking 50% more damage. |

![Phase 1 on a phone: three reservoir cells with violet rings leak virus while the T cell slashes one](images/stages-01.jpg)

Phase 1. Long COVID hides in 3 reservoir cells, each labelled and leaking virus.

![Phase 2: Long COVID in the cortex with 4 dark tendrils running out to neurons, and 4 dots after its health bar](images/stages-02.jpg)

Phase 2. Its 4 tendrils run into neurons and drain the brain. The dots after its health bar count the tendrils still plugged in.

![Long COVID collapsed: dimmed, with a gold ring around it, ×1.5 above it, a gold health bar, and the shout IT COLLAPSED · HIT IT](images/stages-03.jpg)

All 4 tendrils cut: it collapses for 4 s. The gold ring and gold health bar mean your hits do 50% more damage.

![Phase 3: three smaller Long COVID copies, each with one tendril, and three health bars labelled fatigue, brain fog and palpitations](images/stages-04.jpg)

Phase 3. Three copies, 1 tendril each. Each health bar names that copy’s symptom.

### Symptoms

Long COVID throws one symptom at a time: the first 3 s after it comes out, then each one 5 s after the last ends. Its name fills the screen, with a line under it saying what to do. Collapsing Long COVID cancels the symptom it’s running. In the relapse, each copy has its own symptom and the copies take turns.

| Symptom | What it does | Length | How to get through it |
| --- | --- | --- | --- |
| Brain fog | The screen goes dark except 190 px around your T cell. Long COVID and its lash still glow through. | 5 s | Fight what’s close, and head for its glow. |
| Palpitations | 3 heartbeats, 1.2 s apart. Each sends a pair of rings out from Long COVID at 430 px/s; a ring costs 8. | 3 beats | Dash through each ring as it reaches you. |
| Breathlessness | Breathes in, pulling you toward it at 150 px/s, then blasts out: 12 damage and a hard push within 280 px. | 2 s, then the blast | Get out of the dashed circle before it breathes out. |
| Fatigue | A 380 px aura: inside it you slow to 62% while your combo is under 5. | 6 s | Keep a 5 combo going. Hitting Long COVID keeps the combo timer alive. |

![Brain fog: the screen dark except a clear patch around the T cell, with BRAIN FOG across the top](images/stages-05.jpg)

Brain fog. Only the patch around your T cell stays clear; Long COVID shows as a faint glow.

![Palpitations: two red rings spreading out from Long COVID toward the T cell](images/stages-06.jpg)

Palpitations. Each heartbeat sends out a pair of red rings; dash through them as they reach you.

![Breathlessness: a large dashed circle around Long COVID with the T cell inside it, being pulled in](images/stages-07.jpg)

Breathlessness. The dashed circle is the blast’s reach. It pulls you in for 2 s, then blasts out.

### Rules

- Virus waves come every 8, 16 or 18 s by phase, with 6, 3 or 2 virions, up to 28 on screen.
- A seed that gets into a neuron makes it a factory.
- In the cortex, infections and factory bursts cost the brain a quarter of what they cost elsewhere.
- Two fog clouds drift around the cortex and hide virions; a vaccinated T cell still sees their outline. Long COVID and its warning line show above them.
- Power-up picks now also come after the kidneys, so you reach the brain with 4 power-ups and up to 3 evolutions.
- Winning kills all virus, adds 1,500 score and shows the ending card, “Revenge served”, with campaign stats. Play again starts a new campaign.
- Losing retries the whole brain stage, warm-up included.

### How the build applies

| Item | Against Long COVID |
| --- | --- |
| Perforin | Poisons it, like a factory. |
| Interferon | A neuron with a tendril in it sounds the alarm. The ring hurts Long COVID and its copies, and cuts every tendril it reaches. Each alarm also charges backup, so calls keep coming even with little virus around. |
| Clonal expansion, Migration | Your clone’s slashes and your dashes hit it and cut its tendrils. |
| Memory T cells | Counts only once you have 40 kills of every variant. |
| Fever | Reservoirs don’t count toward its 3 factories. Its drain stops after 15 brain health in the whole fight; the speed-up and virus slow-down keep going. |
| Exhaustion resistance | Fatigue slows you to 82% instead of 62%. |
| Backup cells | Each has a boss move, below. |

### Backup against Long COVID

Added Dec 20, 2026 so backup helps in the boss fight. Before, only the NK cell touched Long COVID, and only once no factory was up. Now each cell has a boss move, and one call takes about 4% of Long COVID’s whole health, main body and relapse copies together (5% vaccinated, 9% with IFN-γ's double squad). The fight lasts about 2 minutes, so you get several calls, and backup does about 40% of the damage. The vaccine makes the cells stay longer but doesn’t make them hit it harder. The cells that bite it stay at its edge, so it stays visible.

| Backup cell | Against Long COVID | Share of a call |
| --- | --- | --- |
| Macrophage | Goes for it at speed and takes a bite (18 damage) every 0.25 s. | about 1.4% |
| Neutrophils | Half of the 6 throw their net over it, hitting every copy under the net: 50 damage, and it’s slowed to 40% for 3 s. The other half keep netting virus. | about 0.8% |
| B cell | Every third antibody (or any, when no virion is in range) goes at it. It’s coated for 4 s and takes 25% more damage from everything, your hits included. | about 0.7%, plus the boost |
| NK cell | Goes for it before factories (60 damage a second). | about 1.1% |

![Long COVID in the cortex wrapped in a neutrophil net and ringed with little antibody Ys, a macrophage biting its right edge and the B cell on its left](images/stages-08.jpg)

Backup on Long COVID: netted, coated in antibodies, and a macrophage chewing at its edge.

### Balance

Bots played the brain stage 3 times per build. Times include the warm-up.

| Bot | Build | Wins | Stage time |
| --- | --- | --- | --- |
| Strong | Every power-up and evolution | 3 of 3 | 58–65 s |
| Medium | 6 picks (Perforin, Clonal, Fever, Memory, Serial, Migration), vaccinated | 3 of 3 | 70–79 s |
| Medium | No picks, vaccinated | 3 of 3 | 120–131 s |
| Weak | Memory, Interferon, Clonal, Perforin, Resident; 60% vaccinated | 2 of 3 | 101–107 s |
| Weak | Clonal, Serial, Effector, Memory; not vaccinated | 2 of 3 | about 141 s |
| Weak | Perforin, Fever, Interferon, Clonal; not vaccinated | 2 of 6 | 144–145 s |

In full 5-stage campaigns with random picks, the medium bot beat Long COVID on the first try all 3 times (69–75 s). The weak bot got past the heart once in 3 runs, then beat Long COVID on its second try. Before the Fever cap, the weak Fever build lost the brain in all 3 runs; with the cap, 3 of its 4 losses were the T cell going down. After the Dec 19 rework (6 s backup, new evolutions), the medium bot beat Long COVID on the first try in all 4 campaigns, in 45–78 s. Once backup fought Long COVID (Dec 20), the medium bot with no picks took 75–97 s for the brain instead of 108–122 s, finishing with the brain at 50–87% instead of 39–53%. The weak bot took 94–114 s instead of 127–151 s, and lost 1 of 3 when its T cell went down. After the boss rework (Dec 20), bots with no picks, vaccinated, won all 11 fights. The medium bot’s boss part took 44–65 s (78–97 s with the warm-up), leaving the brain at 50–65%. The weak bot left it at 9–47%, and the best bot beat the boss in 35–46 s. Long COVID collapsed 3–13 times a fight.

Playtesting found the reworked boss died too quickly, so it was retuned the same day for a fight of about 2 minutes: more health, collapses that are rarer and weaker, and less brain damage in the cortex. Then the medium bot with no picks won 4 of 4, taking 123–159 s and leaving the brain at 33–47%; with 6 picks it took 88–96 s. The best bot won 3 of 3 in 87–125 s, and the weak bot won 2 of 4, losing its T cell both times.

On Dec 21, 2026, passive regen (4 health a second after 2 s unhurt) was removed and puffs come early when the field is clear. With no healing at all mid-stage, the medium bot with no picks died in every heart and kidneys run, so health now refills on each area clear and boss phase change. Then that bot won 18 of 20 stage runs, and a strong bot with picks cleared stages 25–35% faster. In the boss fight the medium bot won 6 of 6; the weak bot won 1 of 3, dying in phase 2 both times it lost.

### Open questions

- Does about 2 minutes feel right? Bots take 2–2.5 minutes with no picks and about 1.5 with 6 picks; people with a full build may be faster.

## Look and tone

Menus and story bits feel like 2020: empty streets, lockdown news, that dread. The fights are where you get your revenge.

The fights and the screens are drawn in a soft biology style: [Art and UI](art-and-ui.md) has the details.

- Before each stage, a story card shows the date, a scrolling news ticker and a short bit of story.
- The card then names the new backup cell and the variant, and warns when the variant partly dodges your vaccine.
- The ending card shows your campaign score, kills and best combo.

![The story card before the lungs stage, dated December 2020](images/stages-09.jpg)

## What each stage looks like

Screenshots from a phone in landscape.

**Lungs, bronchi.** An Alpha puff splits at the branch; one cell is already a factory.

![Lungs, bronchi: Alpha virions coming down the branches, and a factory](images/stages-10.jpg)

**Heart, capillaries.** Delta virions ride the blood toward the muscle cells.

![Heart, capillaries: Delta virions and heart muscle cells](images/stages-11.jpg)

**Gut, small intestine.** An Omicron swarm in the gut, with villi cells along the wall.

![Gut, small intestine: an Omicron swarm and villi cells](images/stages-12.jpg)

**Kidneys, glomerulus.** Delta and Omicron together in the looping filter.

![Kidneys, glomerulus: Delta and Omicron virions in the looping filter](images/stages-13.jpg)

**Brain, blood–brain barrier.** The warm-up area, with neurons and two drifting fog clouds.

![Brain, blood–brain barrier: neurons and fog clouds in the warm-up area](images/stages-14.jpg)
