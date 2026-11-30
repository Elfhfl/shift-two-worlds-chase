# SHIFT: Two Worlds Chase

**One maze. Two chases.** Every step you take counts in two worlds at once.
In **World A** a hunter is chasing you. In **World B** you are chasing a runner.
You can only watch one world at a time — and the world you are *not* watching speeds up.

Made for **GitHub Game Off 2026** (theme: **SHIFT**).

▶ **Play in the browser:** [https://elfhfl.github.io/shift-two-worlds-chase/](https://elfhfl.github.io/shift-two-worlds-chase/)

![Main menu](screenshots/title.png)

| Mode select | Character select |
|---|---|
| ![Mode select](screenshots/menu.png) | ![Character select](screenshots/select.png) |

| World A (you are hunted) | World B (you hunt) |
|---|---|
| ![World A](screenshots/world_a.png) | ![World B](screenshots/world_b.png) |

## How to play

| Key | Action |
|---|---|
| Arrows / WASD | Move (you move in both worlds at once) |
| Shift / Q / Tab | Shift between World A and World B |
| Space | Use your character's skill (hold a direction to aim Breaker) |
| P / Esc | Pause |
| M | Mute |

- **Win:** catch the runner in World B.
- **Lose:** get caught by the hunter in World A.
- Mobile: on-screen D-pad, SWITCH WORLD and SKILL buttons.

## The SHIFT idea

- **Shift worlds:** both chases always run; switching is the core decision.
- **Observer effect:** the world you are not watching runs faster, so every look has a cost.
- **Shift up / shift down:** the ranked ladder moves you up and down five ranks.
- Sounds from the unseen world reach you muffled, as if through a wall.

## Modes

- **Tutorial:** a six-step guided lesson with frozen enemies (move, shift, use your skill, win).
- **Normal:** practice, new random maze every game.
- **Ranked:** ROOKIE → RUNNER → SHIFTER → PHASER → MASTER. Enemies get faster each rank, skills unlock at SHIFTER, 90-second limit. Progress is saved in your browser.
- **Daily map:** everyone gets the same maze today.
- **Challenge links:** after a **ranked** win, copy a link with your map and time and send it to a friend. They play the exact same maze and difficulty and see whether they beat you. No server needed.

## Characters

| Character | Skill |
|---|---|
| Sprinter | Dash: move faster for a short time |
| Breaker | Smash any inner wall for good (both worlds) and surge forward |
| Disruptor | Stun the enemy in the world you are watching |
| Phantom | Smoke: slow the enemy in the world you are watching |
| Bruiser | Knock the hunter back or pull the runner closer |

## Tech

- A single self-contained `index.html`: plain JavaScript, Canvas 2D, no engine, no build step.
- Mazes are procedurally generated from a seed (three layout families), and enemy AI uses the same seed, so daily maps and challenge links are fully reproducible.
- **All audio is synthesized live with the Web Audio API** (music and sound effects). There are no audio files or samples.

## AI use

AI-assisted development was used, as allowed by the Game Off rules:
- Game code was written and iterated with AI assistance (Claude). Balance values were tuned with automated bot simulations.
- The music and sound effects were generated in code (Web Audio synthesis) with AI assistance; no AI audio models or third-party audio were used.
- The title illustration was generated with ChatGPT image generation (gpt-image), and the character sprites were also created with AI image generation. No existing artwork or characters were used as references.

## License

Code released under the MIT License (see `LICENSE`).
