# run-forever

Flowers die in a week, so I wrote her some that run forever.

A 20 second vertical reel made with code. The camera comes down into a field of roses and lilies, the evening turns from pink to violet, the flowers start to glow, and at night the fireflies write "forever".

The finished video is `run-forever.mp4` (1080x1920).

## Running it

Needs Node 18+.

```bash
npm install
npm run dev
```

| Link | What you see |
|---|---|
| http://localhost:5173/ | the full reel, fitted to your screen |
| http://localhost:5173/?reel | only the garden |
| http://localhost:5173/?walk | walk around it yourself |

Add `&q=medium` or `&q=low` if it is slow.

## Where to change things

| What | File |
|---|---|
| opening lines and handle | `src/night/Reel.jsx` |
| what the fireflies write | `src/night/FireflyHearts.jsx` |
| which flowers grow, and how many | `src/night/DayNightFlowers.jsx` |
| sky colours | `src/world/Landscape.jsx` |
| timing of day and night | `src/night/tod.js` |
| the code typed under the scene | `src/night/CodeEditor.jsx` |

## Credits

This repo is inspired by [@arpita_techai](https://instagram.com/arpita_techai) and the Her Garden project in [creative-code-reels](https://github.com/Argupta99/creative-code-reels). The roses, lilies, sky, text and ending are my own version.

Made with React Three Fiber and Three.js.
