<p align="center">
  <a href="https://electranox.github.io/igaming-demos/"><img src="img/readme/hero.jpg" width="100%" alt="iGaming Demos: Duvardan Kaçış, Süper Vole and Nakavt running on a phone"></a>
</p>

<p align="center">
  <b>Five original betting-style mini-game prototypes, playable right in the browser on a phone or a desktop.</b><br>
  Demo credits only · no real money · 18+
</p>

<p align="center">
  <a href="https://electranox.github.io/igaming-demos/"><img src="https://img.shields.io/badge/Live_site-Play_all_five-6d4aff?style=for-the-badge" alt="Live site"></a>
</p>

---

This is a personal portfolio project. I designed and built five small, self-contained casino-style game prototypes from scratch: a prison-break wall puncher, a football-tennis rally, a 3D boxing match, a scrapyard tower of wrecked cars and a battle of spinning tops. All five are written in TypeScript and three.js, run in any modern browser, and were built with AI-assisted prototyping using Claude Code.

Each game has a full round loop and an RTP of 78%. Four of them share the same exact multiplier math (cash out or lose, multipliers capped at x2,000, the house edge on the first step); in Topaç Arenası you bet on the winner. All have a responsive phone and desktop layout, sound, and win celebrations. The UI is in Turkish; Duvardan Kaçış, Süper Vole, Hurda Kulesi and Topaç Arenası also speak English. Every game runs on a **demo balance only**: there are no payments, no accounts and no backend, and nothing can be won or lost for real.

## ▶ Play now

No install, no login. Open a link on your phone or computer.

| Game | What it is | Play |
| --- | --- | --- |
| **Duvardan Kaçış**<br><sub>Escape Through the Wall</sub> | First-person prison break: punch through 10 to 20 walls toward 2,000x, avoid the iron blocks | [![Play Duvardan Kaçış](https://img.shields.io/badge/Play-Duvardan_Ka%C3%A7%C4%B1%C5%9F-ff8a1f?style=flat-square)](https://electranox.github.io/igaming-demos/duvardan-kacis.html) |
| **Süper Vole**<br><sub>Super Volley</sub> | Football-tennis rally in a stadium: keep the ball in play and climb toward 2,000x, on four difficulties | [![Play Süper Vole](https://img.shields.io/badge/Play-S%C3%BCper_Vole-7ed321?style=flat-square)](https://electranox.github.io/igaming-demos/super-vole.html) |
| **Nakavt**<br><sub>Knockout</sub> | 3D boxing: every landed punch climbs the ladder toward 2,000x | [![Play Nakavt](https://img.shields.io/badge/Play-Nakavt-ff4f8b?style=flat-square)](https://electranox.github.io/igaming-demos/nakavt/) [![Over the shoulder](https://img.shields.io/badge/Camera-Over_the_shoulder-ff4f8b?style=flat-square)](https://electranox.github.io/igaming-demos/nakavt/?cam=ots) |
| **Hurda Kulesi**<br><sub>Scrap Tower</sub> | Scrapyard crane: stack wrecked cars, every one that stays raises the multiplier | [![Play Hurda Kulesi](https://img.shields.io/badge/Play-Hurda_Kulesi-ffc21a?style=flat-square)](https://electranox.github.io/igaming-demos/hurda-kulesi.html) |
| **Topaç Arenası**<br><sub>Spinner Arena</sub> | Spinning-top battle in a night stadium: pick the last one standing, build your own top | [![Play Topaç Arenası](https://img.shields.io/badge/Play-Topa%C3%A7_Arenas%C4%B1-4aa8ff?style=flat-square)](https://electranox.github.io/igaming-demos/topac-arenasi.html) |

All five are also linked from the landing page: **[electranox.github.io/igaming-demos](https://electranox.github.io/igaming-demos/)**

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

> *Keep the ball in play. Every touch lifts the multiplier, all the way to 2,000x, and you decide when to take the money.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/super-vole-r8-01-start.jpg" width="230" alt="Before the serve: bet, start button and difficulty in one bar"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r8-02-rally.jpg" width="230" alt="Mid-rally at x2.38 with the joystick and the cash-out button"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r8-03-auto-play.jpg" width="230" alt="Auto play with the number of rounds left on the main button"></td>
    <td align="center" width="25%"><img src="img/readme/super-vole-r8-04-mac-sayisi-2000x.jpg" width="230" alt="Match point at x2,000: a win of 20,000 on a bet of 10"></td>
  </tr>
  <tr>
    <td align="center"><sub>Bet, start, difficulty: one bar</sub></td>
    <td align="center"><sub>Run to the ball, cash out when you like</sub></td>
    <td align="center"><sub>Auto play counts down the rounds left</sub></td>
    <td align="center"><sub><i>MAÇ SAYISI</i> (Match point) at x2,000</sub></td>
  </tr>
</table>

A one-on-one football-tennis rally on a grass court in a packed stadium. The ball comes over the net, you run to it with the joystick, and your player sends it back with a pass, a volley or a bicycle kick. Every good touch climbs one step up the multiplier ladder. Cash out at any point, or reach x2,000 and **MAÇ SAYISI** (match point) pays out automatically.

**How to play**

1. Set your bet (1 to 500 demo TL) and the difficulty: Kolay (Easy), Orta (Medium), Zor (Hard) or Çok Zor (Very hard). Then press **BAŞLA** (Start).
2. Touch anywhere in the lower part of the court and drag to run (WASD or arrow keys on a desktop). Get to the ring on the grass before the second bounce and your player hits the ball at once.
3. A good touch raises the multiplier and the rally goes on. A miss, a net ball, an out or a double bounce loses the bet.
4. After one good touch, press **PARAYI AL** (Cash out) to take bet × multiplier.
5. Or open **OTOMATİK** (Auto): choose the multiplier or the number of touches to cash out at and the number of rounds, and watch.

| Difficulty | Opponent | First steps | Touches to x2,000 | First touch |
| --- | --- | --- | --- | --- |
| Kolay | Çaylak (Rookie) | x1.13 · x1.29 · x1.47 | 59 | 69% |
| Orta | Usta (Pro) | x1.24 · x1.54 · x1.91 | 35 | 62.9% |
| Zor | Kaptan (Captain) | x1.43 · x2.06 · x2.96 | 21 | 54.5% |
| Çok Zor | Kral (King) | x1.79 · x3.21 · x5.77 | 13 | 43.6% |

**Highlights**

- Five players modelled entirely in code, one opponent per difficulty, moved by motion-capture clips
- A stadium with a full crowd, a scoreboard that keeps the score, an umpire, line judges and a cameraman
- Left- and right-footed kicks, chosen by the side the ball comes from, and a slow-motion bicycle kick
- Every sound is synthesized while you play: boot on ball, footsteps on grass, the crowd, the referee's whistle and three stadium tracks
- Turkish and English, on phones (portrait or landscape) and desktops

**Math**

- Exact **RTP 78%** on every difficulty, wherever you cash out: the chance of reaching a multiplier × that multiplier is always 0.78. With the joystick this assumes that you reach the ball.
- The house edge sits entirely on the first touch (0.78 ÷ the first step). Every later touch is fair (current multiplier ÷ next one).
- Outcome first: the randomness of every touch is drawn at BAŞLA. Which kick you see and who your opponent is are only for show.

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

## Hurda Kulesi · *Scrap Tower*

> *Stack one wreck on another. The tower pays more with every car, until it comes down.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/hurda-kulesi-01-crane.jpg" width="230" alt="A wrecked car hangs from the crane over a small tower"></td>
    <td align="center" width="25%"><img src="img/readme/hurda-kulesi-02-tower.jpg" width="230" alt="Nine cars up, high over the scrapyard"></td>
    <td align="center" width="25%"><img src="img/readme/hurda-kulesi-03-collapse.jpg" width="230" alt="The tower falls apart"></td>
    <td align="center" width="25%"><img src="img/readme/hurda-kulesi-04-win.jpg" width="230" alt="KAZANDIN sign after cashing out"></td>
  </tr>
  <tr>
    <td align="center"><sub>Let go of the car with <i>BIRAK</i></sub></td>
    <td align="center"><sub>Nine cars up</sub></td>
    <td align="center"><sub>One too many</sub></td>
    <td align="center"><sub>Cashed out in time: <i>KAZANDIN!</i></sub></td>
  </tr>
</table>

A magnet crane swings wrecked cars over a platform in a hand-drawn scrapyard. Press **BIRAK** (Drop): if the car stays, the multiplier goes up; if the tower falls, the bet is lost. **PARAYI AL** (Cash out) takes bet × multiplier after any car.

**Highlights**

- Eleven kinds of cars: the heavy ones raise the multiplier more and are just as much less likely to stay
- Four difficulties with towers of 20, 15, 12 or 10 cars, and auto play with a target car
- An original looping funk-rock soundtrack and effects cut from real recordings, with separate switches for music and effects

**Math**

- Exact **RTP 78%** after every car: the chance that the tower stands × its multiplier is always 0.78. The multiplier is capped at x2,000.
- The whole round is fixed when the first car is dropped. When and where you let go changes only how it looks, and the rules in the game say so.

<p align="center"><a href="https://electranox.github.io/igaming-demos/hurda-kulesi.html"><b>▶ Play Hurda Kulesi</b></a></p>

---

## Topaç Arenası · *Spinner Arena*

> *Pick the top that outlasts all the others.*

<table>
  <tr>
    <td align="center" width="25%"><img src="img/readme/topac-arenasi-01-pick.jpg" width="230" alt="Six tops in the arena, two of them picked"></td>
    <td align="center" width="25%"><img src="img/readme/topac-arenasi-02-battle.jpg" width="230" alt="A top is thrown out of the arena"></td>
    <td align="center" width="25%"><img src="img/readme/topac-arenasi-03-win.jpg" width="230" alt="The tiger top wins and pays"></td>
    <td align="center" width="25%"><img src="img/readme/topac-arenasi-04-workshop.jpg" width="230" alt="The workshop with the crests"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pick one top or several</sub></td>
    <td align="center"><sub>They clash and leave one by one</sub></td>
    <td align="center"><sub>The last one spinning pays</sub></td>
    <td align="center"><sub>Build your own top in <i>ATÖLYE</i></sub></td>
  </tr>
</table>

Four, six or eight spinning tops, each with its own spirit animal, fight in a cel-shaded night stadium until one is left. Every pick is a bet of its own, and at least one top stays without a bet.

**Highlights**

- Sixteen tops, and another line-up at every visit
- A workshop for the player's own top: weapon, paint, metal, crest, tip, trail and name. Only the tip changes its chance to win, and its odds change with it
- In one round in four on average, lightning multiplies the odds of one top by x2, x3, x5 or x10
- Turkish and English, portrait and landscape, separate switches for music and effects

**Math**

- **RTP 78%** for every choice of tops, lightning included: the less likely a top is to win, the higher its odds.
- The winner, the order of leaving and the lightning are fixed when the round starts. The clashes only act it out, and the rules in the game say so.

<p align="center"><a href="https://electranox.github.io/igaming-demos/topac-arenasi.html"><b>▶ Play Topaç Arenası</b></a></p>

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

- **AI-assisted prototyping.** All five games were designed and built with Claude Code, from written design specs and step-by-step plans to code, tests and automated screenshot checks.
- **TypeScript + three.js, built with Vite.** A shared engine package (game clock, seeded RNG, integer money math, Turkish number formatting) is reused by all five games.
- **Logic separate from presentation.** Each game's rules are a pure TypeScript state machine with no DOM and no timers. A presenter turns its transitions into scene, UI and audio choreography.
- **Fair, testable math.** Outcomes are drawn first from a seeded RNG stream, separate from any cosmetic randomness, and multipliers use exact integer math. 624 Vitest tests cover the engine and all five games, including RTP checks for every game.
- **Visuals.** Duvardan Kaçış draws everything procedurally, with no image or model files. Süper Vole builds its stadium and crowd at runtime; its players are sculpted by a script from solid shapes, skinned to one skeleton and packed losslessly to about 2 MB. Hurda Kulesi is hand-drawn-style 2D art made with AI image tools, then cut, corrected and animated in code. Topaç Arenası models its tops and stadium in code; its spirit animals were made with an AI image model. Nakavt uses rigged GLB fighters driven by motion-capture boxing clips and a procedural rig, with shadow-map-free fighter shadows and a GPU-instanced crowd.
- **Post-processing.** MSAA and bloom in Duvardan Kaçış, Süper Vole and Nakavt, plus custom finishing passes in Süper Vole and Nakavt: vignette and light sharpening in Süper Vole, radial zoom blur and chromatic aberration in Nakavt.
- **Synthesized audio.** Duvardan Kaçış and Süper Vole synthesize every sound effect at runtime. Nakavt layers recorded effects and a crowd loop over the same synth engine, which takes over whenever a file is missing.
- **Soundtrack.** The music of Hurda Kulesi and Topaç Arenası was made with AI music tools and cut into seamless loops. The effects of Hurda Kulesi are CC0 recordings.
- **Automated checks.** Playwright smoke tests play real rounds on phone and desktop viewports and fail on console errors; for Nakavt, a frame-by-frame check verifies that the over-the-shoulder camera never hides the opponent's face.
- **Single-file builds.** Duvardan Kaçış and Süper Vole each ship as one self-contained HTML file that even runs offline.

## Source code

This repository holds only the built, playable files. The source code lives in a private repository and is **available on request**.

---

<p align="center">
  <sub>Prototypes for portfolio purposes. Demo credits only: no real money, no payments, no accounts. 18+.</sub>
</p>
