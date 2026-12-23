# Boreal in detail

<p align="center"><b>English</b> · <a href="usage.es.md">Español</a></p>

What Boreal produces, every way to run the command and how to develop it. To install it, see the [README](../README.md).

## How it works

```
URL ─► yt-dlp ─┬─► captions (manual or automatic) ─────────────┐
               ├─► audio ─► local Whisper (when no captions) ──┤─► transcript.md
               └─► video ─► ffmpeg (scene changes) ─► frames/*.jpg + frames.md
                                                     │
                             your AI reads it all ─► answers / summarizes / reviews
```

Your AI does the watching: Boreal only prepares the material. It uses the site's captions when there are any, and Whisper on your computer when there are none. Output goes to `~/boreal-data/<id>/` (change it with `BOREAL_DIR`): `index.md`, `transcript.md`, `frames.md`, `frames/`, `activity.md` and `focus.md`.

- **Where to look:** `activity.md` maps second by second how much the picture moves and what is heard (voice, music, silence), plus the lines where the speaker points at the screen ("as you can see"). The 3 hottest moments are extracted at 4 fps as **contact sheets** (4x3 grids with timestamps) that the AI opens to see the motion.
- **Storyboard and segments:** Boreal builds a **storyboard** of the whole video (about 100 frames in 5x4 sheets) that the AI looks at first to tell a lesson from b-roll, news clips or a sales pitch. It also skips the empty frames of fades.
- **Cache:** the video (720p, AV1 when available) and the audio stay in `<id>/media/` until they go 15 days unused (`BOREAL_CACHE_DAYS`). `--no-cache` deletes them right away.

## Running it yourself

```bash
boreal look URL                               # transcript + keyframes
boreal look URL --no-frames                   # transcript only (fast)
boreal look URL --max-frames 60 --interval 15 # tutorials with a lot of code on screen
boreal look URL --whisper                     # ignore the site's captions
boreal look URL --focus 1:20-1:35             # dense frames + contact sheets of a range
boreal look URL --burst 0:12-0:16             # single full-resolution frames for fine detail
boreal look ~/renders/my-video.mp4            # a local file
boreal look -h                                # every option
```

`boreal ver` is the same as `boreal look`. `--cookies FILE` uses another cookies file and `--no-cookies` none at all.

## For developers

```bash
git clone https://github.com/aurora33labs/boreal-ai-eyes.git && cd boreal-ai-eyes
./install.sh
```

This runs `boreal setup`, puts `boreal` in `~/.local/bin` and links the skill into `${CLAUDE_CONFIG_DIR:-~/.claude}/skills`. It works with the system `python3`, with nothing else to install. Don't also install the plugin on that computer, or the skill shows up twice.

**Advanced:** to keep Boreal on a home server and use it from your other computers over Tailscale, see [docs/server.md](server.md).
