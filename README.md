# No Retreat, No Surrender: neon

A full-screen page where the neon sign lights up line by line, on loop.

Live: https://2-human.github.io/no-retreat-neon/

- Plain static files, no build step: `index.html` and `assets/`.
- The sign is split into an "off" base plus one light layer per line; the page adds the layers together on a canvas, following the timeline in `index.html`.
- Full-screen button (or press F / double-click), Pause (or Space). Controls hide after 2.5 s idle.
- iPhone: Safari can't do full screen on a page, so use Share → Add to Home Screen; it then opens full screen.
- Respects "reduce motion": shows the sign fully lit, without flicker.

Source artwork: Voodoo Neon product image (watermark kept).
