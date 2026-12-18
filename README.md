# Uplink dialogue prototype

A bare-bones prototype for a text-based game: a radio-call style dialogue screen with two placeholder character portraits, a spinning neon green wireframe globe between them, a typewriter text box and branching reply choices.

## Run it

Open `index.html` in any browser. No build step.

## Controls

- Space, Enter or click: advance the dialogue
- 1, 2, 3 or click: pick a reply

## Writing dialogue

All dialogue lives in the `DIALOGUE` object near the top of the script in `index.html`. Each node has a speaker (`who`), one or more `lines`, and then either `next` (the following node) or `choices` (each with `text` and `next`). Characters are defined in `CHARS`.
