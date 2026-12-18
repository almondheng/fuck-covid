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

It plays as one campaign: your score, backup charge and vaccine carry from stage to stage (T cell health refills). A new variant partly dodges the vaccine (Delta a bit, Omicron a lot), so its strength drops and that stage's bubbles become booster bubbles that bring it back to full. Progress is saved, so you can continue from the last stage you reached; failing a stage retries it from how you started it. The final boss is still to be designed.

Controls: WASD to move, mouse to aim, click or J to slash, right click or Shift to dash strike, E (or Q, L, middle click) to call backup. On touch: drag on the left to move, and use the slash, dash and backup buttons on the right (hold slash to keep slashing).

Single file: open `index.html` in a browser. No dependencies.
