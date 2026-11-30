<p align="center">
  <img src="https://raw.githubusercontent.com/impact-connect-in/.github/main/assets/video-banner.png" alt="Impact Connect Video Engine. Short videos every day, built in the open." width="100%">
</p>

<p align="center">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-0E6B45?style=for-the-badge">
  <img alt="Built with" src="https://img.shields.io/badge/built%20with-Remotion-0E6B45?style=for-the-badge">
  <img alt="Runs on" src="https://img.shields.io/badge/runs%20on-GitHub%20Actions-0E6B45?style=for-the-badge">
  <img alt="Price" src="https://img.shields.io/badge/cost-Rs%200-0E6B45?style=for-the-badge">
</p>

## What it is

A small engine that makes a short, voiced video every day for Impact Connect. It runs on free GitHub Actions, so it costs nothing to run.

It turns a plan (one idea per day) into a 1080x1920 video with a Hindi voice, ready to share.

## How it works

1. **Plan.** The 90-day plan of short ideas is in `content/shorts.json`. Longer ones are in `content/longs.json`.
2. **Voice.** `scripts/tts.mjs` makes the voice track. A character counter in `usage/` stops generation before the free credits run out.
3. **Video.** [Remotion](https://www.remotion.dev) draws the video from the templates in `src/` (`ICShort.tsx` for shorts, `ICLong.tsx` for longer ones).
4. **Review first.** Each day needs a source check before it renders, so nothing guessed goes out.
5. **Publish.** `scripts/publish-instagram.mjs` posts once and writes down what it posted so nothing goes out twice.

The daily run is in `.github/workflows/daily-render.yml`. A second run shortly after is a backup in case GitHub delays the first.

## Try it on your computer

```
npm ci
npm run dev
```

This opens the Remotion studio so you can see the video. To make a file:

```
npx remotion render src/index.ts ICShort out/short.mp4 --props '{"day":9}'
```

## Keys stay secret

Passwords and keys live in encrypted GitHub Actions secrets. They are never in the code.

## Help and ideas

- Idea for a new video or a fix? [Open an issue](https://github.com/silasantosh/ic-video-engine/issues/new).
- Remotion has its own licence. It was checked for individual and nonprofit use before we adopted it. Check yours if you reuse this.

## Licence

MIT. See [LICENSE](LICENSE).

Part of [Impact Connect](https://github.com/impact-connect-in). Free tools for Indian nonprofits. Started by Santosh.
