# TactileLens training report

A single static web page (`index.html`) by Aaron Seth Nagtalon (Aaeyron), part of the TactileLens capstone.

It covers:

- **Part 1: the final offline formula model (v3).** PP-FormulaNet_plus-S fine-tuned on our own worksheet photos and screenshots: the dataset split, what it trained on, training loss and validation per epoch, the held-out test by topic, the versions compared, and the effect in the offline app (wrong formulas reaching Braille 32 -> 3). Seven charts, each with its numbers.
- **Part 2: early trials on public data.** im2latex-100k filtered to general-algebra notation: filter rules, counts, leak guard, two preliminary fine-tuning runs, what changed during fine-tuning, and an early online vs offline comparison. Kept as written in November 2026.

This repository holds only the page. No datasets, checkpoints or code are included; charts are embedded in the page. There is no build step and no server code: Vercel serves `index.html` as a static site.
