![Boreal: eyes for AIs to watch videos](docs/img/boreal-hero.gif)

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support us on Ko-fi" height="36"></a></p>

# Boreal

Eyes for AIs to watch videos. Paste a link from YouTube, Instagram, TikTok, X, Vimeo or Pinterest, or point it at a video file, and your AI can watch it: it reads the transcript, looks at the key frames and sees where things move on screen. Then it summarizes it, answers your questions or pulls out the steps of a tutorial.

Everything runs on your computer. There are no paid APIs and no accounts to create.

![From a video to your AI's answer: transcript, keyframes and motion map](docs/img/boreal-pipeline.png)

> **Where it works:** Boreal is a command-line tool, so any AI agent that can run commands on your computer and open images can use it: [Claude Code](https://claude.com/claude-code), Codex, Gemini CLI, Cursor and others. The one-step install and the ready-made skill are built and tested for Claude Code. Chat apps that cannot run commands on your computer (claude.ai, ChatGPT or Gemini on the web, phone apps) cannot use it.

## Install it with a prompt

Paste this into your agent (Claude Code, Codex…) and it installs everything, asking you before it touches your system:

```text
Install Boreal for me by following https://github.com/aurora33labs/boreal-ai-eyes/blob/main/INSTALL.md. Show me each command before running anything that installs system packages.
```

The agent installs `uv`, the `boreal` command, ffmpeg, yt-dlp and a local Whisper (plus the plugin, in Claude Code), then tests it on a short video. Restart your agent when it is done.

## Install it by hand

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/):
   - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
2. Install Boreal and what it uses:
   ```bash
   uv tool install git+https://github.com/aurora33labs/boreal-ai-eyes
   boreal setup     # installs ffmpeg, yt-dlp, deno and Whisper; shows the commands and asks first
   boreal doctor    # checks that everything is in place
   ```
3. Teach your agent to use it:
   - **Claude Code:** add the skill.
     ```bash
     claude plugin marketplace add aurora33labs/boreal-ai-eyes
     claude plugin install boreal@boreal
     ```
   - **Other agents:** point them to [skills/boreal/SKILL.md](skills/boreal/SKILL.md), the plain-text instructions for watching a video. Or just ask: "run `boreal look <link>`, read the `index.md` it writes and open the images it lists".

`boreal setup` uses winget on Windows, Homebrew on macOS and pacman, apt or dnf on Linux. Boreal is tested on Linux; on macOS and Windows the setup is written but not yet tested on real machines. If you try it there, [tell us how it went](https://github.com/aurora33labs/boreal-ai-eyes/issues).

## Use it

Paste a link in your agent and ask:

```text
watch https://youtu.be/VIDEO and tell me how they set up X
summarize this reel in steps: https://www.instagram.com/reel/…
check my render for glitches: ~/renders/my-video.mp4
```

In Claude Code the skill loads on its own when you share a video; you can also call it by name: `/boreal:boreal <link>`.

### Instagram

Instagram almost always asks for a signed-in session. Export the cookies of a **secondary account** in Netscape format to `~/.config/boreal/cookies.txt` and run `chmod 600` on it. Boreal uses that file on its own, and `boreal doctor` tells you which sites it covers. The steps are in [docs/server.md](docs/server.md#3-cookies-instagram-and-youtube-when-it-blocks-the-ip).

## How it works

Boreal prepares the material and your AI does the watching. It uses the site's captions when there are any, and Whisper on your computer when there aren't. It also saves the key frames and marks where most of the movement is.

![What Boreal produces: index, transcript, frames, storyboard, activity and key moments](docs/img/output.png)

You can run it yourself too:

```bash
boreal look URL                   # transcript + frames
boreal look URL --no-frames       # transcript only (fast)
boreal look ~/renders/my-video.mp4
```

All the options, the files it writes and the developer guide: [docs/usage.md](docs/usage.md). To keep it on a home server: [docs/server.md](docs/server.md).

## Maintenance

- Sites change and break yt-dlp now and then. If downloads fail, run `boreal setup --update`.
- To update Boreal: `uv tool upgrade boreal33`. The plugin updates itself.

## Support the project

Boreal is free. If it is useful to you, [buy us a coffee on Ko-fi](https://ko-fi.com/aurora33).

## Notice

Downloading content may go against the terms of service of YouTube, Instagram and other sites. Boreal is meant for personal study: don't redistribute what you download.

## License

Copyright (C) 2026 Aurora33

Boreal is free software: you can redistribute it and modify it under the terms of the [GNU Affero General Public License v3.0](LICENSE). If you offer it as a network service, you must publish the source code of your version.
