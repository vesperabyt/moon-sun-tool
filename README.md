# Moon & Sun

**▶ Live demo:** https://moon-sun-tool.pages.dev/

> Turn two short texts into an animated sun-and-moon sky scene.

Moon & Sun is a tiny animated poetry tool. You write a 'sun text' and a 'moon text' (plus an optional title), pick a colour palette, and the page types your words into a living sky where the sun and moon take turns. Clicking the sky makes it explode into particles. The whole scene can be presented fullscreen, recorded as a video, exported as a high-quality PNG image, or exported as a single ready-to-send HTML file with your texts, colours and song baked in.

## Features

- Separate Sun and Moon texts with an optional opening title; Ctrl+Enter to begin
- Classic and custom colour palettes for the sky, sun and moon
- Click the sky to trigger a particle explosion; replay and edit texts at any time
- Add your own song to accompany the animation
- Record the animation as a video (MP4 where the browser supports it) and download it
- Export a high-quality PNG image (up to 3840px on the longest side) of the current moon, sun and poem, exactly as displayed
- Export one self-contained HTML file containing your texts, colours and song; fullscreen present mode

## How to use

1. Open the live demo (or `index.html` locally).
2. Write the sun's words and the moon's words, and optionally a title.
3. Choose colours, then press Begin (or Ctrl+Enter).
4. Click the sky to make it explode; use the toolbar to replay, edit texts, add a song or change colours.
5. Record a video, export a high-quality PNG image of the scene, or export a standalone HTML file to share.

## Run locally

No build step and no dependencies. Clone the repository and open `index.html` in any modern browser:

```bash
git clone <this-repo-url>
cd <repo-folder>
# then simply open index.html, or serve it:
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Vanilla HTML, CSS and JavaScript in a single self-contained file. Everything runs fully client-side in the browser — there is no backend, no account and no tracking, and your files never leave your device.

## License

MIT — free to use, modify and share.
