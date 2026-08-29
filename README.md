# Heavy and Light

A browser game for young children about comparing weight, built around a
working balance scale. One self-contained `index.html` — no build step, no
dependencies.

## Play

Serve the folder over HTTP and open `index.html`:

```bash
python3 -m http.server 8123
# then open http://localhost:8123/index.html
```

It needs a local server rather than `file://` — the preloader fetches assets
and hands them to the page as blob URLs, which `file://` blocks.

## How it plays

1. A bird flies in and introduces the idea.
2. The balance assembles itself, piece by piece.
3. She sits in a pan to show that the heavier side goes down.
4. Eight rounds: drag two objects into the pans and see which is heavier —
   apple/watermelon, feather/stone, pencil/book, ball/football,
   bike/bus, phone/laptop, dog/elephant, eraser/lunch box.
5. Confetti, and a Play Again that restarts without re-downloading anything.

## Notes

* Fixed 1920×1080 stage, scaled uniformly to fit — always exactly 16:9.
* The balance is a real rig: the beam pivots on its hub and carries the pans
  and whatever is sitting in them. Pivot points, the pans' rim curve and every
  sprite anchor were measured from the artwork's own pixels.
* Assets are WebP and Ogg/Opus (Chrome, Edge, Firefox, Safari 15+).
  Total payload 6.3 MB.
* Everything is preloaded behind a progress bar before the play button appears;
  any failed fetch is non-blocking and falls back to the original URL.
* Speech is optional — with no engine, a broken one, or a silent one, the
  dialogue still types out.
* Portrait phones get a "turn your device sideways" prompt.
