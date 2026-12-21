# Power-ups and progression

> A copy of the [Fuck COVID design](https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC) Claude Doc, kept in sync with it. Edit the Claude Doc, not this file.
>
> [Overview](overview.md) · [Stages](stages.md) · [Enemies](enemies.md) · [Power-ups and progression](power-ups.md) · [Art and UI](art-and-ui.md) · [Chaos](chaos.md)

Backup, the vaccine, power-up picks between stages and T cell evolutions are all built. Everything you earn carries through the whole campaign. The final boss is balanced against them.

## Backup

Your other immune cells are backup you call in when it gets hairy. Calling them is a hero moment: they come crashing in and the screen lights up.

- Kills charge the backup bar, and a factory kill charges a tenth of it. When it is full, press E or tap BACKUP on a phone to call every unlocked cell at once for 6 seconds, about 8 once vaccinated.
- Backup kills count, but give half points and don’t add to your combo, so your own kills still feel best.
- Each stage unlocks one more cell, and each keeps its real job.

| Cell | Unlocks in | In the game | Real job |
| --- | --- | --- | --- |
| Macrophage | Lungs | Engulfs virions whole | Eats pathogens and dead cells |
| Neutrophils | Heart | A fast swarm that throws sticky nets that trap virions | Throws out nets of DNA that trap microbes |
| B cell | Gut | Fires antibodies; tagged virions are slowed and can’t get into cells | Makes antibodies that block virus from entering cells |
| NK cell | Kidneys | Hunts down factories and destroys them | Kills infected cells |

**Backup called in the alveoli.** The macrophage (pale green) crashes in beside a factory.

![Backup called in the alveoli: the macrophage arrives next to a factory](images/power-ups-01.jpg)

## Vaccine

The vaccine works like a real mRNA vaccine, and it is a skill reward: nothing else gives spike fragments, so players who keep popping the bubble play the harder version of each stage.

1. From wave 2, a vaccine bubble drifts in with a puff, through whichever opening that puff uses. Each slash or dash that hits it cracks it, and the 3rd hit pops it and wastes it; hits less than 0.3 s apart count once. A weak bot now gets vaccinated in 5 of 8 lungs runs, against 0 of 8 when one touch popped it.
2. Left alone, it rides the current to a healthy cell, which becomes a spike cell: it shows spike proteins but never makes virus.
3. Kill the spike cell and grab its spike fragments, the way killer T cells really learn.
4. Vaccinated, you hit 1.5 times harder, backup charges 1.5 times faster and lasts 30% longer, and virions are outlined so they are easier to spot.

![A vaccine bubble with two white cracks beside the T cell, under the warning 'careful · 1 more hit pops it'](images/power-ups-02.jpg)

A bubble after two stray hits: two cracks, and a warning that one more hit pops it.

One bubble comes per wave until you are vaccinated. Getting vaccinated also earns an evolution on the spot (see Picks). For now one spike cell is enough; how many it takes will depend on power scaling once more power-ups exist.

**The bubble arrives.** It comes in mixed with a Delta puff, so you have to fight around it.

![A vaccine bubble arriving inside a Delta puff at the mouth of the capillaries](images/power-ups-03.jpg)

**The spike cell.** The pale blue cell with spikes is the one to kill; the purple cells are factories.

![A spike cell glowing with spikes, next to two factories](images/power-ups-04.jpg)

## Boosters

A new variant partly dodges the vaccine, as in real life. When it first shows up the vaccine weakens, and that stage’s bubbles come as booster bubbles that bring it back to full. The story card warns you.

| New variant | Stage | Vaccine strength afterwards |
| --- | --- | --- |
| Delta | Heart | 60% of what you had |
| Omicron | Gut | 30% of what you had |

The drops multiply, so skipping the booster in the heart leaves 18% in the gut. The kidneys bring no new variant.

## Picks

Built Dec 18; on Dec 19 evolutions moved to the moment you get vaccinated. After each stage you clear you pick a new power-up, and each vaccine or booster you get earns an evolution that makes the T cell itself stronger.

1. After each stage you clear, choose A or B: two power-ups picked at random from the ones you don’t have yet (changed Dec 20; it used to list them all). It lasts for the rest of the campaign.
2. The moment you grab the last spike fragment, the fight pauses and you choose between two random evolutions you don’t have yet. A booster earns one the same way. The buttons wait 0.6 s so a stray tap can’t pick. You keep it only if you clear the stage; failing drops it. A stage where your vaccine is already at full strength has no bubble, so no evolution.
3. Each option shows what it does and the real biology behind it, with no pairing hints: players find the pairs themselves. Under the options, a line lists what your T cell has.
4. Power-up picks come after the lungs, heart, gut and kidneys, so you reach the final boss with 4 power-ups. Evolutions come only from the vaccine and boosters, so you bring at most 3: one each from the lungs, heart and gut. The campaign ends with the boss, so there are no picks after it.
5. Each power-up pick is saved as you make it: quit mid-pick and Continue brings you back to it.
6. What you carry shows as a row of small icons under the HUD, power-ups first and then evolutions in gold. Hover one to see its name and effect; on a phone, tap one to pause. The pause screen lists everything with its effect, and marks an evolution won this stage as kept only if you clear it.

![HUD icon row with a hover label, and the pause screen listing power-ups and evolutions](images/power-ups-05.jpg)

Your kit on the HUD (hovering Serial killer) and on the pause screen.

![Power-up pick on a phone after the lungs: all six power-ups, including Fas ligand, each with what it does and the biology behind it](images/power-ups-06.jpg)

The power-up pick on a phone after the lungs: all 6 power-ups, no hints.

![Evolution pick headed Vaccinated on a phone: all six evolutions, each with its effect and the biology behind it, over the paused fight](images/power-ups-07.jpg)

The evolution pick on a phone, the moment you’re vaccinated in the lungs. The fight waits, dimmed, behind it.

### Power-ups

| Power-up | Real biology | What it does |
| --- | --- | --- |
| Perforin | The protein killer T cells use to punch holes in infected cells | Every virion you kill pops a moment later and hurts virus within 75 px (30 damage). A virion a pop kills pops too, so packed swarms go off in chain reactions. Your hits still poison factories and Long COVID: up to 3 stacks, each 12 damage a second for 4 seconds |
| Clonal expansion | T cells copy themselves when they find their target | Every 15-kill combo spawns a clone T cell beside you for 6 seconds. It copies each slash, aimed at whatever is closest to it |
| Interferon | A cell under attack sends out an alarm that puts the tissue around it on guard and calls in other immune cells | When a virion latches onto a healthy cell, the cell sounds an alarm: the virion dies and a ring runs out 280 px, hurting every virion it passes (35 damage). Each alarm also adds 5 to your backup charge, and the backup meter flashes. Each cell then rests for 4 seconds. A neuron with a Long COVID tendril in it counts as under attack too: its alarm adds 2.5 charge, and the rings also hurt Long COVID and its tendrils. The alarm’s kills are the cell’s, not yours, so they add no combo and no kill charge |
| Fever | Fever slows the virus and speeds up immune cells, but it is hard on the body | While 3 or more factories are up, you move 30% faster and virus 30% slower, but the organ loses 1.2 health a second (at most 15 in the whole boss fight) |
| Memory T cells | Immune memory answers faster to an infection it has seen before | Once you have killed 40 of a variant, counted across the campaign, you hit it 40% harder |
| Fas ligand | Killer T cells also carry a death signal that makes infected cells they touch destroy themselves | Your slash reaches 110 px instead of 85 and sweeps 140° instead of 105°. It is the only way to widen the slash |

Perforin and Interferon were reworked on Dec 20, after playtesting found both useless. Most virions die in one slash, so poison rarely mattered, and Interferon’s shield couldn’t be seen. The alarm ring is Almond’s design. In bot runs (medium bot, 4 runs each), either one keeps the organ almost untouched:

| Build | Heart time | Heart organ left | Gut time | Gut organ left |
| --- | --- | --- | --- | --- |
| No picks | 66–94 s | 59–96% | 83–100 s | 56–86% |
| Perforin | 58–73 s | 84–98% | 56–85 s | 90–98% |
| Interferon | 70–76 s | 98–100% | 66–87 s | 94–100% |

Against Long COVID, Interferon at first made the fight about 30% longer: with less virus to kill, backup charged slowly. Almond asked for Interferon to strengthen backup too, so each alarm now adds backup charge. A tendril’s alarm adds half as much, so a few tendrils can’t fill backup while you stand still (with 4 tendrils in, about one call every 40 s). Medium and weak bots against Long COVID, 4 runs each (weak: 3), vaccinated:

| Bot, build | Boss fight | Backup calls | Brain left |
| --- | --- | --- | --- |
| Medium, no picks | 103–161 s | 8–11 | 25–62% |
| Medium, Interferon before | 94–178 s | 5–8 | 49–88% |
| Medium, Interferon now | 119–167 s | 6–8 | 62–91% |
| Weak, Interferon before | 203–276 s | — | — |
| Weak, Interferon now | 156–255 s | 6–9 | 73–84% |

In the stages the extra charge is a small boost: heart and gut runs got a few seconds faster, and leftover charge carries into the next stage.

![Perforin in the gut: a swarm of virions going off in a chain of green pop rings, combo at 32](images/power-ups-08.jpg)

Perforin. One kill set off a chain of pops through the swarm: each green ring is a virion bursting.

![Interferon in the windpipe: two cells labelled alarm! with pale rings spreading out from them and virions splatting where the rings passed](images/power-ups-09.jpg)

Interferon. Two cells under attack sound the alarm, and their rings kill the virus they pass.

### Evolutions

Each evolution changes how you play, not just how hard you hit: a vaccinated T cell should feel overpowered. Reworked with Almond on Dec 19.

| Evolution | Real biology | What it does |
| --- | --- | --- |
| Serial killer | A killer T cell lets go of one infected cell and goes straight for the next | **Rampage.** Every kill resets your slash and dash and adds 10% speed, up to 5 stacks. Stacks fade 1.5 s after your last kill |
| Effector memory | Experienced T cells strike faster | **Twin strike.** Every slash swings twice: a backhand follows 0.06 s later |
| IFN-γ | Killer T cells release interferon-gamma, which rallies other immune cells | **Double squad.** Backup brings two of every cell and lands with a shockwave that hits and throws back virus within 300 px |
| Tissue-resident memory | Some T cells settle in an organ and guard it | **Sentinels.** Each cell you free from a factory gets a sentinel T cell that cuts down the nearest virion within 110 px every 0.5 s. Its kills count as backup kills |
| Migration | T cells crawl and squeeze through tissue fast | **Razor trail.** 3 dash charges, each dash goes 30% further, and every dash leaves a trail for 1 s that cuts any virion crossing it |
| Exhaustion resistance | T cells wear out in long fights, and some resist that | **Unstoppable.** At combo 10 or more you take no damage and kill virions just by touching them. The boss still pushes you back gently |

![Six game scenes in a 3 by 2 grid, one per evolution: Rampage, Twin strike, Double squad, Sentinels, Razor trail, Unstoppable](images/power-ups-10.jpg)

The six evolutions. Top: Rampage’s afterimages and green ring, Twin strike’s second swing, Double squad’s shockwave. Bottom: a sentinel cutting down a virion in its range, a razor trail across the tube, and Unstoppable’s gold glow running a line of virus over.

### Builds

Picked together, these make a run feel different.

| Build | Power-up | Evolution | Why it works |
| --- | --- | --- | --- |
| Chain reaction | Perforin | Effector memory | Twin strike kills more per swing, and every kill pops into the virus beside it |
| Army | Clonal expansion | Serial killer or Exhaustion resistance | Rampage keeps the kills coming so clones keep spawning; Unstoppable lets you wade in to keep the combo |
| Commander | Backup cells (always on) | IFN-γ | Two of every cell and a shockwave with every call-in |
| Guardian | Interferon | Tissue-resident memory | Cells under attack fight back with alarm rings and freed cells get a sentinel, so areas hold while you chase puffs |
| Speed | Fever | Migration | Three razor-trail dashes in a row while the virus is slowed |

Serial killer and Exhaustion resistance also pair with each other: Rampage keeps the kills coming, so the combo stays above 10 and you stay Unstoppable.

![Fever in the gut: four factories up, an orange tint, a gold ring around the T cell from Exhaustion resistance](images/power-ups-11.jpg)

Fever in the gut. Four factories are up, so the screen turns orange and the organ bar drains. The gold ring around the T cell shows Exhaustion resistance at combo 10 or more, from before it became Unstoppable.

### Open questions

- The numbers are starting values to tune in playtests. In bot runs, picks help without making the game trivial: a medium bot wins every stage with or without them, and a weak phone bot that lost the heart 2 of 3 times without picks won the campaign 2 of 3 times with them.
- Fever is hard on a weak player: a phone bot with Fever finished the gut at 12% organ health.
- Memory T cells counts kills from the start of the campaign, so picking it after the lungs makes Alpha count at once. Delta and Omicron reach 40 kills partway through their first stage.
- The starting slash (85 px, 105°) is hard on sloppy players. A weak bot won the lungs 1 of 8 times, against 7 of 8 with the earlier 100 px, 132° slash. Up to 46% fewer virions and 40% cheaper infections in the lungs didn’t bring it back; the medium bot clears the lungs every time. Since spawns come from random openings (Dec 19), the medium bot also ends the lungs at 52–84% organ health instead of 96–100%. Almond chose to playtest the lungs before easing them.
- Dec 19 rework, in bot runs: with the 6 s backup, the medium bot with no evolution wins the boss 5 of 6 times in 145–161 s (with 9 s it won 3 of 3 in about 133 s). With one evolution it wins 3 of 3 with Effector memory (80–91 s), IFN-γ, Sentinels or Unstoppable, 5 of 6 with Serial killer, and only 3 of 6 with Migration. The bot barely dashes, so Rampage and Razor trail need a human playtest. The campaign bot still clears every stage on the first try and beats the boss in 45–78 s instead of 80–101 s.

## What carries between stages

The game plays as one campaign, and progress is saved after each stage you clear.

| What | Between stages |
| --- | --- |
| Score, kills and best combo | Carries over |
| Backup charge and unlocked backup cells | Carries over |
| Vaccine strength | Carries over, weakened by new variants |
| T cell health | Refills |
| Organ health | Starts full |
| Power-ups and evolutions | Carry over. An evolution you pick mid-stage is kept only once you clear that stage |

Continue picks up the campaign where you left it, including a pick you hadn’t made yet. Failing a stage retries it from how you started it.
