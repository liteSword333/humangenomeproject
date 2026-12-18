# Human Genome Project

A bare-bones prototype for a text-based game: a radio-call style dialogue screen with two placeholder character portraits, a spinning neon green wireframe globe between them, a typewriter text box and branching reply choices.

## Title screen

On open, a black CRT screen waits for a click or key (browsers need that before they allow sound). It then powers on and plays the intro beats (falling birth-rate graph that crashes through the axis, then a ruler that stops just short of 6 inches; click to skip), types glitchy green boot text with synthesized typewriter clicks, and shows the title. Press Enter to go to the dialogue. Edit `TITLE_LINES` in `index.html` to change the text; the last line is shown large.

## Run it

Open `index.html` in any browser. No build step.

## Controls

- Space, Enter or click: advance the dialogue
- Menu icon (top left) or Esc: Restart (back to the start of the call) or Quit (powers the screen off, back to the title)
- 1, 2, 3 or click: pick a reply (arrow keys move between replies)

## Writing dialogue

All dialogue lives in the `DIALOGUE` object near the top of the script in `index.html`. Each node has a speaker (`who`), one or more `lines`, and then either `next` (the following node) or `choices` (each with `text` and `next`). Characters are defined in `CHARS`.
