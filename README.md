![in-media video engine](brand-assets/video-engine-cover.png)

# in-media video engine

The engine behind [in-media](https://in-media.in/), a free website for making short videos from plain text.

Started by Santosh.

## What it does

You write what each video should say. The engine adds a voice and makes a vertical video you can post.

| Step | What happens |
|:--|:--|
| 1. Write | Add one entry per video in a text file |
| 2. Voice | The engine reads it out in Hindi |
| 3. Make | It builds a 16 second vertical video |
| 4. Check | A check catches mistakes before it renders |

## Who it is for

Anyone who wants short videos made from plain text. No editing skills needed. No paid tools needed.

## Try it

| Step | Do this |
|:--|:--|
| 1 | Install the files: `npm ci` |
| 2 | See a preview: `npm run dev` |
| 3 | Make a video: `npm run render` |

## Good to know

- It runs on free GitHub Actions. Keys are kept as secrets, never in the files.
- The 90-day video plan is in `content/shorts.json`.
- Every video needs a source check before it goes out.
