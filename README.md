<h1 align="center">Shreyansh Dadheech</h1>

<p align="center">
  <strong>I build software on my own and ship it.</strong><br>
  3D tools, video tooling, MCP servers, and automation that runs offline.
</p>

<p align="center">
  <a href="https://shreydadheech.tech"><img src="https://img.shields.io/badge/shreydadheech.tech-0A0A0A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://instagram.com/shreydecodes"><img src="https://img.shields.io/badge/@shreydecodes-0A0A0A?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://github.com/shreyanshdadheech?tab=repositories"><img src="https://img.shields.io/badge/repositories-0A0A0A?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

---

## What I am building

### [ReelKit](https://github.com/shreyanshdadheech/reelkit)

Offline command line tools for short vertical video. Word timed captions in four styles, EBU R128 loudness normalisation to -14 LUFS, free stock image and b-roll search across Wikimedia, Openverse, NASA and the Internet Archive, and a checker that tells you what is wrong with a video before you post it.

No API keys, no account, no subscription. Python and ffmpeg. Runs on CUDA or Apple silicon.

The interesting part: captions are drawn with Pillow and composited with ffmpeg `overlay` rather than the `ass` or `drawtext` filters, because a lot of ffmpeg builds ship without libass and libfreetype and those filters simply do not exist. This approach works on every build and is identical across platforms.

`Python` `ffmpeg` `Whisper` `Pillow`

### Ribonic

A desktop application that turns a floor plan into a furnished 3D home. Ships with an MCP server exposing 23 tools, so an AI assistant can lay out walls, place furniture, set finishes, run a daylight study and render a walkthrough by itself.

`Tauri` `Rust` `Three.js` `TypeScript` `MCP`

---

## What I work with

**Languages** Python, TypeScript, JavaScript, Rust, Dart

**Building** Tauri, Next.js, Three.js, FastAPI, Electron

**Media** ffmpeg, Whisper, Pillow, Blender

**Infra** Cloudflare Workers, Vercel, Docker, SQLite, Redis

**AI tooling** Model Context Protocol servers, local models, Ollama

---

## How I work

Offline first wherever it is possible. A tool that needs an account and a monthly fee to do something a 200 line script can do is a tool I will eventually replace.

Small, readable scripts over frameworks. Most of what I ship is plain functions in plain files.

Verify rather than assume. Every number in anything I publish is checked against a primary source, and I say out loud what I could not confirm.

---

## Open to

Pull requests on anything of mine, including very small ones. Issues with a reproduction are always welcome.

Collaboration on developer tooling, 3D on the web, and MCP servers.

---

## Elsewhere

| Where | What is there |
|---|---|
| [shreydadheech.tech](https://shreydadheech.tech) | Site, work and the paid kits |
| [@shreydecodes](https://instagram.com/shreydecodes) | Short videos explaining how things actually work |

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=shreyanshdadheech&show_icons=true&hide_border=true&theme=dark&hide_title=true&hide=issues" alt="GitHub stats" height="150">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shreyanshdadheech&layout=compact&hide_border=true&theme=dark&langs_count=8" alt="Top languages" height="150">
</p>
