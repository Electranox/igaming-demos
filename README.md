<p align="center">
  <a href="https://electranox.github.io/igaming-demos/"><img src="img/readme/hero.jpg" width="100%" alt="iGaming Demos: Duvardan Kaçış, Süper Vole and Nakavt running on a phone"></a>
</p>

<p align="center">
  <b>Three original 3D betting-style mini-game prototypes, playable right in the browser on a phone or a desktop.</b><br>
  Demo credits only · no real money · 18+
</p>

<p align="center">
  <a href="https://electranox.github.io/igaming-demos/"><img src="https://img.shields.io/badge/Live_site-Play_all_three-6d4aff?style=for-the-badge" alt="Live site"></a>
</p>

---

This is a personal portfolio project. I designed and built three small, self-contained casino-style game prototypes from scratch: a prison-break wall puncher, a football-tennis rally and a 3D boxing match. All three are written in TypeScript and three.js, run in any modern browser, and were built with AI-assisted prototyping using Claude Code.

Each game has a full round loop (bet, play, cash out or lose), the same exact multiplier math (RTP 78%, a ladder up to x2,000, the house edge on the first step), a responsive phone and desktop layout, sound, and win celebrations. The UI is in Turkish. Every game runs on a **demo balance only**: there are no payments, no accounts and no backend, and nothing can be won or lost for real.

## ▶ Play now

No install, no login. Open a link on your phone or computer.

| Game | What it is | Play |
| --- | --- | --- |
| **Duvardan Kaçış**<br><sub>Escape Through the Wall</sub> | First-person prison break: punch through 10 to 20 walls toward 2,000x, avoid the iron blocks | [![Play Duvardan Kaçış](https://img.shields.io/badge/Play-Duvardan_Ka%C3%A7%C4%B1%C5%9F-ff8a1f?style=flat-square)](https://electranox.github.io/igaming-demos/duvardan-kacis.html) |
| **Süper Vole**<br><sub>Super Volley</sub> | Football-tennis rally: choose your shot and your risk on every touch | [![Play Süper Vole](https://img.shields.io/badge/Play-S%C3%BCper_Vole-7ed321?style=flat-square)](https://electranox.github.io/igaming-demos/super-vole.html) |
| **Nakavt**<br><sub>Knockout</sub> | 3D boxing: every landed punch climbs the ladder toward 2,000x | [![Play Nakavt](https://img.shields.io/badge/Play-Nakavt-ff4f8b?style=flat-square)](https://electranox.github.io/igaming-demos/nakavt/) [![Over the shoulder](https://img.shields.io/badge/Camera-Over_the_shoulder-ff4f8b?style=flat-square)](https://electranox.github.io/igaming-demos/nakavt/?cam=ots) |

All three are also linked from the landing page: **[electranox.github.io/igaming-demos](https://electranox.github.io/igaming-demos/)**

---

## Duvardan Kaçış · *Escape Through the Wall*

> *Punch through the prison walls with your bare fists, all the way to 2,000x, and hope the next block isn't iron.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/duvardan-kacis-r6-01-wall-12-of-20.jpg" width="230" alt="Wall 12 of 20 on Kolay, with the real chance of breaking it"></td>
    <td align="center" width="25%"><img src="img/readme/duvardan-kacis-r6-02-uzman-iron.jpg" width="230" alt="Uzman: the iron blocks revealed after a hold"></td>
    <td align="center" width="25%"><img src="img/readme/duvardan-kacis-r6-03-escape-2000x.jpg" width="230" alt="The last wall opens onto daylight at x2,000"></td>
    <td align="center" width="25%"><img src="img/readme/duvardan-kacis-r6-04-ozgursun.jpg" width="230" alt="ÖZGÜRSÜN! banner after a full escape"></td>
  </tr>
  <tr>
    <td align="center"><sub>Kolay, wall 12 of 20: <i>ŞANS</i> shows the real odds</sub></td>
    <td align="center"><sub>Uzman: the iron blocks are revealed</sub></td>
    <td align="center"><sub>Wall 20 breaks onto daylight at x2,000</sub></td>
    <td align="center"><sub><i>ÖZGÜRSÜN!</i> (You're free!) +₺20,000</sub></td>
  </tr>
</table>

You are locked in a prison cell, seen in first person through a pair of hand-drawn comic-book fists. Each wall has a few framed candidate blocks: pick one and punch it. A safe block shatters in a burst of debris and light and raises your multiplier. An iron block sets off the alarm and you're caught. Grab your winnings and slip away, or keep punching through concrete, brick, stone and granite until the last wall breaks open onto daylight at 2,000x.

**How to play**

1. Pick a bet (₺1 to ₺500) and a difficulty: Kolay (Easy, 20 walls), Orta (Medium, 15), Zor (Hard, 12) or Uzman (Expert, 10).
2. Press **BAŞLA** (Start). The whole round is decided up front.
3. Tap one of the red-framed blocks, or press **RASTGELE** (Random). Your fists hit it two or three times.
4. Safe block: the wall breaks, the multiplier climbs and you walk into the next cell. Iron block: the alarm goes off and the round ends.
5. After at least one wall, press **PARAYI AL** (Cash out) whenever you like. Break the last wall and x2,000 pays automatically.
6. Or let **OTO** (Autoplay) run 10 to 100 rounds with a target wall and a required loss limit.

**Highlights**

- Four difficulties, 10 to 20 walls, all ending at x2,000; each has its own block layout (2 to 4 blocks, 1 or 2 iron)
- Cells in four materials spread over the run: concrete, brick, stone and a gold-trimmed granite vault wall
- Hand-drawn SVG fists that alternate hands and aim at your block; cracks grow with every hit
- Iron reveal with sparks, a spinning alarm light and a red vignette; an open-air finale with hills, trees and flying coins
- Win tiers BÜYÜK (x10+), MEGA (x50+) and EFSANE / Legendary (x250+) with light rays and a coin shower
- Always-visible multiplier ladder, DEMO and 18+ badges, session timer, rules window with the theoretical RTP
- Every sound effect is synthesized in code; no audio files

**Math**

- Target **RTP 78%**, exact for every stopping strategy: P(reaching wall *k*) × m(*k*) = 0.78 at every wall.
- Ladder m(*k*) = 2000^(*k*/N), rounded down to the kuruş, with N = 20 / 15 / 12 / 10 walls; every difficulty ends at exactly **x2,000**.
- The house edge sits entirely on the first wall (78 / M(1): 53.4% on Kolay, 36.6% on Uzman); every later wall breaks with probability m(*k*−1) / m(*k*), about 68% / 60% / 53% / 47%.
- A full escape is 0.78 / 2,000 = 1 in 2,564 on every difficulty.
- Outcome first, animation second: every wall is drawn at BAŞLA from a dedicated RNG stream, one exact draw per wall. The block you pick never changes the result; where the iron sits and the 2 to 3 hit count come from a separate cosmetic stream.

<p align="center">
  <img src="img/readme/duvardan-kacis-desktop.jpg" width="820" alt="Desktop layout of Duvardan Kaçış with the 20-rung multiplier ladder"><br>
  <sub>Desktop layout on Kolay: wall 12 of 20, with the scrolling 20-rung multiplier ladder on the right.</sub>
</p>

<p align="center"><a href="https://electranox.github.io/igaming-demos/duvardan-kacis.html"><b>▶ Play Duvardan Kaçış</b></a></p>

---

## Süper Vole · *Super Volley*

> *Every touch is a bet. Play it safe with a pass, or go for the bicycle kick and triple your multiplier, all the way to 2,000x.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/super-vole-r6-01-first-touch-picker.jpg" width="230" alt="First touch: the three shot tiles with their real chances"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r6-02-mid-rally.jpg" width="230" alt="Mid-rally at x7.50 after a pass, a volley and a bicycle kick"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r6-03-one-kick-from-2000x.jpg" width="230" alt="At x729 a bicycle kick would reach the x2,000 cap"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r6-04-mac-sayisi-2000x.jpg" width="230" alt="MAÇ SAYISI! at x2,000"></td>
  </tr>
  <tr>
    <td align="center"><sub>First touch: real chances, the house edge included</sub></td>
    <td align="center"><sub>Pass, volley, bicycle kick: x7.50</sub></td>
    <td align="center"><sub>One bicycle kick from the x2,000 cap</sub></td>
    <td align="center"><sub><i>MAÇ SAYISI!</i> (Match point) at x2,000</sub></td>
  </tr>
</table>

Two chibi kids play a football-tennis rally on a sunny, brick-walled courtyard court. On every touch you choose your risk: a safe **PAS** (pass), a riskier **VOLE** (volley), or an acrobatic **RÖVEŞATA** (bicycle kick). Each successful touch multiplies the stake, and you can cash out at any point. Reach x2,000 or land ten in a row and **MAÇ SAYISI** (match point) pays out automatically with a full celebration.

**How to play**

1. Set your stake (1 to 500 demo TL) and press **BAŞLA** (Start). The opponent serves.
2. Pick a shot. Each tile shows the real chance of this touch, its factor and the multiplier you would reach:
   - **PAS**: ×1.25, 62.4% on the first touch, then about 80%
   - **VOLE**: ×2, 39% on the first touch, then 50%
   - **RÖVEŞATA**: ×3, 26% on the first touch, then 1 in 3
3. A hit raises the multiplier and the rally goes on. A miss (net, out or a whiffed bicycle kick) loses the stake.
4. After one successful touch, press **PARAYI AL** (Cash out) to bank stake × multiplier.
5. Reaching x2,000, or ten successful touches, pays out automatically.
6. Optional **JOYSTİK** mode: run your kid to the ball yourself with a virtual stick or WASD / arrow keys.

**Highlights**

- Player-chosen risk on every touch, with three distinct shot animations: inside-foot pass, jumping volley and a full bicycle-kick flip
- Rally progress bar with a chip per touch and a trophy slot for match point
- Comic-book callouts on hits (PERFECTO!, SÜPER VOLE!, RÖVEŞATA!) and misses (FİLEYE!, AUT!, ISKA!, ÇİFT SEKME!)
- BÜYÜK, MEGA and EFSANE win tiers with a sunburst, a count-up and confetti
- Two play modes: pick every shot yourself, or run to the ball with the joystick and let the game pick the shot, on the same multipliers and odds
- Portrait phone layout with a thumb-zone dock, and a desktop layout with a side control panel

**Math**

- Target **RTP 78%**, exact for every strategy: any mix of shots, cashing out after any touch, or the automatic end.
- The house edge sits entirely on the first touch (success 78 / M′); every later touch is fair (success M / M′), where M′ is the multiplier the shot would reach, rounded down to the kuruş.
- The rally is capped at **x2,000**: seven bicycle kicks in a row reach it. Every shot sequence up to ten touches is enumerated in the tests with exact rational arithmetic.
- Outcome first: an exact uniform per touch is drawn at BAŞLA, always the same amount of randomness whatever you play. Your choice only sets the threshold.

<p align="center"><a href="https://electranox.github.io/igaming-demos/super-vole.html"><b>▶ Play Süper Vole</b></a></p>

---

## Nakavt · *Knockout*

> *Every punch that lands climbs the ladder toward 2,000x, and one miss puts you on the canvas.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/nakavt-01-fighter-select.jpg" width="230" alt="Fighter select screen with four boxers"></td>
    <td align="center" width="25%"><img src="img/readme/nakavt-03-over-the-shoulder-hit-327x.jpg" width="230" alt="Over-the-shoulder camera, a hit at 327.39x"></td>
    <td align="center" width="25%"><img src="img/readme/nakavt-04-knockout-loss-side-view.jpg" width="230" alt="NAKAVT! The player is knocked down"></td>
    <td align="center" width="25%"><img src="img/readme/nakavt-05-legendary-win-2000x.jpg" width="230" alt="EFSANE win at 2,000x"></td>
  </tr>
  <tr>
    <td align="center"><sub>Choose one of four boxers</sub></td>
    <td align="center"><sub>Over-the-shoulder camera, 327.39x</sub></td>
    <td align="center"><sub>One miss too many: <i>NAKAVT!</i></sub></td>
    <td align="center"><sub>Top of the ladder: 2,000x</sub></td>
  </tr>
</table>

Pick one of four cartoon boxers, set your bet and difficulty, and step into a neon-lit arena. Each punch either lands and pushes the multiplier up the ladder, or gets slipped, and the counter-punch knocks you out. After every hit you face the same question: cash out now, or throw one more?

**How to play**

1. Choose your boxer: **DEMİR**, **YILDIRIM**, **KRALİÇE** or **FIRTINA**. They look different but have identical odds.
2. Set a bet (₺5 to ₺500) and a difficulty: KOLAY, ORTA, ZOR or ÇOK ZOR.
3. Press **BAŞLA** (Start). *DÖVÜŞ!* (Fight!) opens the round.
4. Throw punches with **SOL / SAĞ** (left / right), the arrow keys, or a double tap on the ring. The side only picks the animated hand.
5. Every landed punch moves you one step up the ladder. Press **PARAYI AL** (Cash out) to collect bet × multiplier.
6. Miss, and the opponent counters: *NAKAVT!* and the bet is lost. Reach the top and 2,000x pays out automatically.

**Highlights**

- Four original fighters as rigged, animated 3D models, with illustrated splash art on the select screen
- Two cameras: a cinematic side view and an [over-the-shoulder view](https://electranox.github.io/igaming-demos/nakavt/?cam=ots)
- Four difficulty levels, each with its own ladder and arena colour palette
- Distinct hooks and uppercuts, hit sparks, flying multiplier numbers, a dodge-and-counter on a miss and a full knockdown
- KAZANDIN, BÜYÜK (5x+), MEGA (15x+) and EFSANE (2,000x) win panels, with coin bursts on the big tiers
- An animated crowd of about 1,000 people, camera flashes, light shafts, haze and an LED ribbon
- A new opponent walks in after every round; the game remembers your boxer, level and bet

**Math**

- Target **RTP 78%**, built so that it holds exactly for every stopping strategy: P(reaching step *k*) × m(*k*) = 0.78 at every step.
- The house edge sits entirely on the first punch; every later punch lands with probability m(*k*−1) / m(*k*).
- Ladders end at exactly **2,000x** on every level: KOLAY has 59 steps, ORTA 35, ZOR 21 and ÇOK ZOR 13.
- One punch, one random value from a dedicated outcome stream. The boxer, the punch side, the opponent and the punch animation never touch it, so they cannot change the odds.

<p align="center">
  <img src="img/readme/nakavt-desktop.jpg" width="820" alt="Desktop side view of Nakavt at the moment of impact"><br>
  <sub>Desktop side view at the moment of impact: the glove connects and the ladder rolls on to 227.97x.</sub>
</p>

<p align="center">
  <a href="https://electranox.github.io/igaming-demos/nakavt/"><b>▶ Play Nakavt</b></a> &nbsp;·&nbsp;
  <a href="https://electranox.github.io/igaming-demos/nakavt/?cam=ots"><b>▶ Over-the-shoulder camera</b></a>
</p>

---

## How it was made

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
  <img src="https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=black" alt="GSAP">
</p>

- **AI-assisted prototyping.** All three games were designed and built with Claude Code, from written design specs and step-by-step plans to code, tests and automated screenshot checks.
- **TypeScript + three.js, built with Vite.** A shared engine package (game clock, seeded RNG, integer money math, Turkish number formatting) is reused by all three games.
- **Logic separate from presentation.** Each game's rules are a pure TypeScript state machine with no DOM and no timers. A presenter turns its transitions into scene, UI and audio choreography.
- **Fair, testable math.** Outcomes are drawn first from a seeded RNG stream, separate from any cosmetic randomness, and multipliers use exact integer math. 551 Vitest tests cover the engine and all three games, including exact rational RTP proofs and Monte Carlo checks for every game.
- **Visuals made in code.** Duvardan Kaçış and Süper Vole draw everything procedurally: canvas textures, toon materials and skinned chibi characters, with no image or model files. Nakavt uses rigged GLB fighters driven by motion-capture boxing clips and a procedural rig, with shadow-map-free fighter shadows and a GPU-instanced crowd.
- **Post-processing.** MSAA and bloom in every game, plus custom finishing passes in Süper Vole and Nakavt: vignette, radial zoom blur on big moments and, in Nakavt, chromatic aberration.
- **Synthesized audio.** Duvardan Kaçış and Süper Vole synthesize every sound effect at runtime. Nakavt layers recorded effects and a crowd loop over the same synth engine, which takes over whenever a file is missing.
- **Automated checks.** Playwright smoke tests play real rounds on phone and desktop viewports and fail on console errors; for Nakavt, a frame-by-frame check verifies that the over-the-shoulder camera never hides the opponent's face.
- **Single-file builds.** Duvardan Kaçış and Süper Vole ship as one self-contained HTML file that even runs offline.

## Source code

This repository holds only the built, playable files. The source code lives in a private repository and is **available on request**.

---

<p align="center">
  <sub>Prototypes for portfolio purposes. Demo credits only: no real money, no payments, no accounts. 18+.</sub>
</p>
