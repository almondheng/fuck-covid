# Working on Fuck COVID

- Design doc: the Claude Doc "Fuck COVID design" (https://claude.ai/artifact/SprAR91jzKkvJp8J1LHaiC). Keep it updated with what's built.
- The design doc is for humans to read, review and edit, not just a log. Keep it structured: short sections with clear headings, tables for things compared on several attributes, numbered steps for flows. Add images (game screenshots, diagrams) where they help. Split into tabs when the content grows, with an overview tab first.
- The repo keeps a copy of the design doc in `docs/design/`: one Markdown file per tab (overview.md, stages.md, enemies.md, power-ups.md, art-and-ui.md, chaos.md), pictures in `docs/design/images/` named `<tab>-NN.jpg` in the order they appear. The Claude Doc is the source: after changing it, re-export the changed tabs (Markdown export per tab; the pictures come from a docx export, scaled to at most 1600 px wide as JPEG) and commit them with the change.
- Keep the README short: what the game is, how to run it, the stages in a line each, controls, and a link to `docs/design`. Details go in the design doc, not the README.
- Discuss design changes with Almond before building them.
- The game is a single file, `index.html`, with no dependencies.
