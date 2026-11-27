<div align="center">

# 🪶 Heavy and Light

**Drag everyday objects onto a working balance scale and find out which one is heavier.**

[![Live demo](https://img.shields.io/badge/▶_Play-live_demo-00C7B7?style=for-the-badge)](https://heavy-and-light-game.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

<img src="game%20assets/start%20screen.webp" width="100%" alt="Heavy and Light title screen: a balance scale in a sunny meadow, tipped down by a watermelon on the left with an apple raised on the right">

</div>

## About

Heavy and Light is a browser game for young children about comparing weight.
A friendly bird introduces the idea, a balance scale assembles itself, and the
child then drags pairs of everyday objects into the pans to see which side goes
down. The goal is an intuitive grasp of *heavier* and *lighter* through a scale
that behaves like a real one.

## Highlights

- **A real balance rig.** The beam pivots on its hub and carries the pans and
  whatever sits in them; pivot points, the pans' rim curve and every sprite
  anchor were measured from the artwork's own pixels.
- **Eight comparison rounds:** apple and watermelon, feather and stone, pencil
  and book, ball and football, toy bike and toy bus, phone and laptop, toy dog
  and toy elephant, eraser and lunch box.
- **Free to experiment.** Each object can go in either pan; the beam tilts
  toward whichever side is heavier, then arrows and spoken lines name the
  heavier and lighter object.
- **Gentle guidance.** A hand nudge shows where to drag, drop zones are
  generous, and after a few honest attempts an object is accepted anyway.
- **An animated host.** The bird flies in, talks, sits in a pan to demonstrate,
  hops for joy and dances on the confetti-filled end screen.
- **Speech that degrades gracefully.** Lines are spoken where the browser
  supports it and always typed out on screen, so the game works silently too.
- **Fast, dependable loading.** Every asset is preloaded behind a progress bar
  before the play button appears; a failed fetch never blocks, and Play Again
  restarts without re-downloading anything.

## How to play

1. Press the play button on the title screen (tap **Tap for sound** if prompted).
2. Watch the bird show how the balance works.
3. Drag the first object into a pan, then the second object into the other.
4. See which side goes down, and listen for which object is heavier.
5. Finish all eight rounds for the celebration, then **Play Again**.

Portrait phones get a "turn your device sideways" prompt: the game is
landscape, on a fixed 1920×1080 stage scaled uniformly to fit, always 16:9.

## Tech stack

- One self-contained `index.html`: HTML, CSS and vanilla JavaScript, no build
  step and no dependencies
- Sprite-sheet animation and a canvas confetti layer
- Web Speech API (SpeechSynthesis) for the bird's lines, with on-screen text
- WebP artwork and Ogg/Opus audio, about 6.3 MB in total
- Cache headers for Vercel (`vercel.json`) and Netlify/Cloudflare Pages (`_headers`)

## Run locally

```bash
git clone https://github.com/aniketchauhan-star/heavy-and-light-game.git
cd heavy-and-light-game
python3 -m http.server 8123
# then open http://localhost:8123/index.html
```

`npx serve .` works too. The game needs a local server rather than opening the
file directly, because the preloader fetches assets and hands them to the page
as blob URLs, which `file://` blocks.

## Project structure

```
heavy-and-light-game/
├── index.html         # the entire game: layout, styles and logic
├── bird/              # the bird's sprite sheets: fly, talk, jump, sit, dance
├── things/            # apple and watermelon artwork
├── game assets/       # objects, backgrounds, title screen, hand nudge, UI art
├── weight machine/    # balance stand, beam and pans
├── sounds/            # background music and effects (Ogg/Opus)
├── vercel.json        # cache headers for Vercel
└── _headers           # cache headers for Netlify / Cloudflare Pages
```

Three asset names contain a space before the extension (`bird/bird happy jump
.webp`, `bird/dancing end screen .webp`, `game assets/toy elephant .webp`).
The references in `index.html` match them exactly, so rename file and
reference together if you tidy them.

## Credits

- Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
