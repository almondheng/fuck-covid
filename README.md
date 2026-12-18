# Fuck COVID

An action game about getting revenge on COVID. You are a killer T cell, and you smash the virus yourself.

Four stages run through the pandemic, each with a story card dated from late 2020 on:

1. **Lungs** (Dec 2020): Alpha. 4 areas: windpipe, bronchi, bronchioles, alveoli. Virus comes in a puff with every breath in.
2. **Heart** (July 2021): Delta, which is bigger and tougher and makes slower, heavier factories. 3 areas: coronary artery, capillaries, heart muscle. Puffs come in on the heartbeat.
3. **Gut** (Dec 2021): Omicron, which is small, fast, comes in big numbers and makes swarming factories. 3 areas: small intestine, villi, crypts. Slow sloshing waves of gut movement.
4. **Kidneys** (spring 2022): Delta and Omicron together. 3 areas: renal artery, glomerulus, tubule. Steady filtered flow.

Each area has 2 waves. When an area is clear, a passage opens and you walk into the next one. Virions come in through each area's one mouth, split into groups and go down different branches. They can't swim: they ride the organ's current and home in on healthy cells. A virion that reaches a cell latches on and takes a moment to get in, so slash it off in time and the cell is saved. Otherwise the cell becomes a factory that bursts out more virus until your T cell kills it. A killed cell regrows after 15 seconds. The virus gets tougher every 2 waves.

**Backup.** Kills charge the backup bar. When it's full, call in every backup cell you've unlocked. Each stage adds one: a macrophage that engulfs virus, neutrophils that throw nets, a B cell that fires antibodies (tagged virions are slowed and can't latch on), and an NK cell that kills infected factories.

**Vaccine.** From wave 2, a vaccine bubble (an mRNA bubble) drifts in with a puff. Don't hit it: if it reaches a cell, that cell shows spike proteins but makes no virus. Kill that spike cell and grab its spike fragments to be vaccinated for the rest of the stage: you hit harder, backup charges faster and lasts longer, and virions are outlined. Hit the bubble and it's wasted, and another comes with a later wave.

**Power-ups and evolutions.** After each stage you clear (except the last), choose 1 of 3 power-ups. Finish a stage fully vaccinated and you also choose 1 of 3 evolutions, which make your T cell itself stronger. Each lasts for the rest of the campaign. If an option pairs well with something you already have, it says so.

| Power-up | What it does |
|---|---|
| Perforin | Your hits poison virions and factories (up to 3 stacks, 4 s, 8 damage a second each). |
| Clonal expansion | Every 15-kill combo spawns a clone T cell that copies your slashes for 6 s. |
| Interferon | Killing a factory makes cells nearby resist latching (2.5x longer) for 8 s. |
| Fever | While 3 or more factories are up, you move 30% faster and virus 30% slower, but the organ loses 1.2 health a second. |
| Memory T cells | Once you've killed 40 of a variant, you hit it 40% harder for the rest of the campaign. |

| Evolution | What it does | Best with |
|---|---|---|
| Serial killer | Every kill jumps to the nearest virion for half damage, and can chain on. | Perforin, Clonal expansion, Exhaustion resistance |
| Effector memory | Slashes come 25% faster. | Perforin, Clonal expansion |
| IFN-γ | Backup lasts 50% longer and every backup cell is stronger. | Backup cells |
| Tissue-resident memory | A factory you kill leaves a resident T cell that knocks virions off that cell. | Interferon |
| Migration | Two dash charges, and each dash goes 30% further. | Perforin, Fever |
| Exhaustion resistance | Half damage while your combo is 10 or more. | Clonal expansion, Serial killer |

It plays as one campaign: your score, backup charge, vaccine, power-ups and evolutions carry from stage to stage (T cell health refills). A new variant partly dodges the vaccine (Delta a bit, Omicron a lot), so its strength drops and that stage's bubbles become booster bubbles that bring it back to full. Progress is saved, so you can continue from the last stage you reached; failing a stage retries it from how you started it. The final boss is still to be designed.

Controls: WASD to move, mouse to aim, click or J to slash, right click or Shift to dash strike, E (or Q, L, middle click) to call backup. On touch: drag on the left to move, and use the slash, dash and backup buttons on the right (hold slash to keep slashing).

Single file: open `index.html` in a browser. No dependencies.
