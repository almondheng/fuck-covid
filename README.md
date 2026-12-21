# Fuck COVID

An action game about getting revenge on COVID. You are a killer T cell, and you smash the virus yourself.

Five stages run through the pandemic, each with a story card dated from late 2020 on:

1. **Lungs** (Dec 2020): Alpha. 4 areas: windpipe, bronchi, bronchioles, alveoli. Virus comes in a puff with every breath in.
2. **Heart** (July 2021): Delta, which is bigger and tougher and makes slower, heavier factories. 3 areas: coronary artery, capillaries, heart muscle. Puffs come in on the heartbeat.
3. **Gut** (Dec 2021): Omicron, which is small, fast, comes in big numbers and makes swarming factories. 3 areas: small intestine, villi, crypts. Slow sloshing waves of gut movement.
4. **Kidneys** (spring 2022): Delta and Omicron together. 3 areas: renal artery, glomerulus, tubule. Steady filtered flow.
5. **Brain** (May 2023): the final boss, Long COVID. A warm-up area (the blood–brain barrier, 2 waves of all three variants), then the boss fight in the cortex. A slow pulse of brain fluid, and brain fog that hides virus (a vaccinated T cell still sees its outline).

Each area has 2 waves. When an area is clear, your T cell's health refills and a passage opens into the next one. Its health doesn't regenerate on its own, so that refill (and the one at each stage start) is the only healing. Virions come in through the tube openings at the edge of the screen (in the kidney tubule, its far end too). Each puff picks one at random, on the organ's rhythm, then splits into groups that go down different branches. Between puffs, a virion or two seeps in through any opening, so there's no safe spot to wait at. Clear the field fast and the virus keeps up: once at most 1 virion is left for half a second, the next puff comes in early (at least 1 s after the last one), and a new wave follows 1.2 s after the last one is cleared. They can't swim: they ride the organ's current and home in on healthy cells. A virion that reaches a cell latches on and takes a moment to get in, so slash it off in time and the cell is saved. Otherwise the cell becomes a factory that bursts out more virus until your T cell kills it. A killed cell regrows after 15 seconds. The virus gets tougher every 2 waves.

**Backup.** Kills charge the backup bar. When it's full, call in every backup cell you've unlocked, for 6 seconds (about 8 once vaccinated). Each stage adds one: a macrophage that engulfs virus, neutrophils that throw nets, a B cell that fires antibodies (tagged virions are slowed and can't latch on), and an NK cell that kills infected factories.

**Vaccine.** From wave 2, a vaccine bubble (an mRNA bubble) drifts in with a puff. Don't hit it: it cracks with each hit and pops on the 3rd. If it reaches a cell, that cell shows spike proteins but makes no virus. Kill that spike cell and grab its spike fragments to be vaccinated for the rest of the stage: you hit harder, backup charges faster and lasts longer, and virions are outlined. Pop the bubble and it's wasted, and another comes with a later wave.

**Power-ups and evolutions.** After each stage you clear (except the brain), choose one of two power-ups, picked at random from the ones you don't have yet. The moment you grab the last spike fragment and get vaccinated or boosted, the fight pauses and you choose one of two evolutions you don't have, which makes your T cell itself stronger. Clear that stage to keep it. Each lasts for the rest of the campaign. What you carry shows as a row of small icons under the HUD: hover one to see what it does, or tap one on a phone to pause. The pause screen lists them all with their effects.

| Power-up | What it does |
|---|---|
| Perforin | Every virion you kill pops a moment later, hurting virus within 75 px (30 damage). A virion the pop kills pops too, so packed swarms go off in chain reactions. Your hits also poison factories and Long COVID (up to 3 stacks, 4 s, 12 damage a second each). |
| Clonal expansion | Every 15-kill combo spawns a clone T cell that copies your slashes for 6 s. |
| Interferon | When a virion latches onto a healthy cell, the cell sounds an alarm: the virion dies and a ring runs out 280 px, hurting every virion it passes (35 damage). Each alarm also adds 5 to your backup charge (2.5 when a tendril set it off). The alarm's kills are the cell's, not yours, so they add no combo and no kill charge. Each cell then rests for 4 s. A neuron with a Long COVID tendril in it counts as under attack too, and the rings also hurt Long COVID and its tendrils. |
| Fever | While 3 or more factories are up, you move 30% faster and virus 30% slower, but the organ loses 1.2 health a second (at most 15 in the whole boss fight). |
| Memory T cells | Once you've killed 40 of a variant, you hit it 40% harder for the rest of the campaign. Against Long COVID, once you've killed 40 of every variant. |
| Fas ligand | Your slash reaches 110 px instead of 85, and sweeps 140° instead of 105°. |

| Evolution | What it does |
|---|---|
| Serial killer | Rampage: every kill of yours resets your slash and refills your dashes, and adds 10% speed (up to 50%) until you go 1.5 s without a kill. |
| Effector memory | Twin strike: every slash swings twice, a forehand and then a backhand 0.06 s later. |
| IFN-γ | Double squad: backup brings twice as many cells, and lands with a shockwave that hits and blasts away virus within 300 px of you. |
| Tissue-resident memory | Sentinels: a factory you kill leaves a resident T cell on that cell, which kills a virion within 110 px every 0.5 s. |
| Migration | Razor trail: 3 dash charges, each dash goes 30% further, and each leaves a trail for 1 s that cuts virus crossing it. |
| Exhaustion resistance | Unstoppable: while your combo is 10 or more you take no damage and virions you touch die. Long COVID's fatigue also slows you less. |

**Long COVID.** The final boss fights in 3 phases while virus keeps coming through the openings. Once it's out, the fight takes about 2 minutes. In the cortex, infections and factory bursts cost the brain a quarter of what they do elsewhere.

| Phase | What happens | How to beat it |
|---|---|---|
| 1. Hiding | Long COVID hides in 3 reservoir cells: tough factories (480 health) that leak small bursts of virus. | Kill all 3. The last one cracks open and Long COVID comes out, and your T cell's health refills (it refills again when Long COVID relapses). |
| 2. Symptoms | Long COVID (12,500 health) plugs 4 tendrils into neurons. Each one drains the brain while it's in. It shows a warning line, then lashes along it (14 damage), and fires seeds at healthy neurons; a seed that gets in makes a factory. Every few seconds it throws a symptom at you (below). Touching it hurts and knocks you back. | Slash or dash through its tendrils (200 health each). Cut all 4 and it collapses for 4 s, taking 50% more damage, then grows them back. A cut tendril grows back on its own after 8 s, so cut them fast. |
| 3. Relapse | Knocked to zero, it shouts "IT'S BACK" and splits into 3 smaller, faster copies (2,800 health each). Each has 1 tendril and 1 of the symptoms, and they take turns using them. | Kill all three. Cut a copy's tendril (140 health) and it's down for 2.5 s, taking 50% more damage. |

It uses one symptom at a time, each announced with a title card. Collapsing the body that's using a symptom stops it.

| Symptom | What it does | How to deal with it |
|---|---|---|
| Brain fog | For 5 s you only see a small circle round your T cell. | Stay close to it. Its lash warning still shows through. |
| Palpitations | 3 heartbeats, each a pair of red rings that spread across the whole arena (8 damage). | Dash as a ring reaches you. |
| Breathlessness | It breathes in for 2 s, pulling you and the virus toward it, then blasts out: 12 damage within 280 px, and everything is thrown back. | Walk away while it breathes in, or dash as it blows. |
| Fatigue | For 6 s your T cell slows to 62% near it while your combo is under 5 (82% with Exhaustion resistance). | Keep a combo of 5 or more going, or stay back. |

Backup fights it too. Each cell has a boss move, and one call takes about 4% of its whole health, main body and copies together (5% vaccinated, 9% with IFN-γ's double squad). You get several calls in a fight, so backup does about 40% of the damage:

| Backup cell | Against Long COVID |
|---|---|
| Macrophage | Goes for it and takes bites out of it. |
| Neutrophils | Half of them throw their net over it: a hit, and it's slowed to 40% for 3 s. |
| B cell | Every few antibodies go at it and coat it: for 4 s it takes 25% more damage from everything, you included. |
| NK cell | Goes for it before anything else. |

Beating it shows the ending card and starts a new campaign. Losing retries the whole brain stage, warm-up included.

**2020 chaos.** Three things keep the fights unhinged:
- **The announcer.** Sweary lines punch in big on screen over the fight: combo milestones ("FUCK YEAH" at 10, "PANDEMIC CANCELLED" at 100), multi-kills, closed factories, a lost combo, getting hurt. There's no voice, just the text and a hit of sound.
- **Junk drops.** A factory you kill drops panic-bought junk 40% of the time (20% for a backup cell's kill), and so does every 30 combo. Walk over it to set it off.

| Junk | What it does |
|---|---|
| Toilet paper | 3 rolls bounce around the organ for 4.5 s, unrolling a ribbon that cuts through virus. |
| Hand sanitizer | A ring sweeps the screen and kills 99.9% of virus: one lucky virion survives, labelled "the 0.1%". It also takes 60% off every factory (and 6% off Long COVID, and 60% off each of its tendrils). |
| Zoom call | The screen splits into a 3x3 call grid for 7 s, with a copy of your T cell in each square that slashes virus there. |
| Face mask | Every healthy cell gets a mask for 10 s. Virions bounce off and can't latch on (any already latched get knocked off), and in the boss fight Long COVID's seeds can't take root. |

- **Breaking news.** Up to twice a stage (never in the boss fight), a news ticker cuts in with an event, each one at most once a stage:

| News | What happens |
|---|---|
| Someone sneezed | After a 2 s warning, a wave of weaker virions (about 24, more in later waves) blasts in from one edge. |
| Super-spreader party | A disco virion (420 health) dances in, spewing virus on the beat. Kill it for +5 combo, 400 points and guaranteed junk. |
| Lockdown | For 6 s the openings are taped shut (nothing comes in) and the virus slows to a crawl. |

It plays as one campaign: your score, backup charge, vaccine, power-ups and evolutions carry from stage to stage (T cell health refills). A new variant partly dodges the vaccine (Delta a bit, Omicron a lot), so its strength drops and that stage's bubbles become booster bubbles that bring it back to full. Progress is saved, so you can continue from the last stage you reached; failing a stage retries it from how you started it.

**Look.** Medical render: glossy, slightly see-through 3D cells under one light, like a medical illustration. The tissue behind is out of focus and the tubes are sharp and wet. Virions are grey balls with spikes in their variant's colour, and they roll the way they drift. Your T cell and the backup cells turn to face where they're going, and their surfaces roll as they move. Long COVID is a giant dark virion with tentacles. The HUD is part of the scene:
- your T cell, ringed by a membrane that is its health;
- the organ, as a small outline that fills with healthy colour;
- backup, as a cell that fills with charge;
- the vaccine, as a bubble.

Notes are in italic serif, and hints sit next to the thing they point at. The screens speak the same way: serif titles, glowing membrane buttons, and each pick shown as a little specimen.

Controls: WASD to move, mouse to aim, click or J to slash, right click or Shift to dash strike, E (or Q, L, middle click) to call backup, Esc or P to pause. On touch: drag on the left to move, and use the slash, dash and backup buttons on the right (hold slash to keep slashing); the small button by the score pauses. The game also pauses when you leave the page. From the pause screen you can resume, restart the stage, or quit to the title (both start the stage over), and turn sound on or off (remembered between visits).

On a phone the game is played sideways. Held upright, a "Turn your phone sideways" screen covers it and the fight pauses. On Android, starting a game also goes full screen and locks landscape; iPhone doesn't allow that, so the prompt does the job.

**Performance.** A device that keeps missing frames drops the canvas resolution, from sharp 2× to 1.5× and then 1×. "Missing frames" means two seconds in a row below 50 fps, or well below the best rate it has shown (so a phone in low-power mode, which runs at 30 Hz anyway, isn't counted as slow). The next area's background, a few hundred ms of per-pixel shading, is built ahead a few ms a frame during play or while the stage card is up, so moving between areas no longer freezes. Kill stains are painted once into the background instead of being redrawn every frame.

Single file: open `index.html` in a browser. No dependencies.
