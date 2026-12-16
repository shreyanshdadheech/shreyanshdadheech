<h1 align="center">Shreyansh Dadheech</h1>

<p align="center">
  <strong>I build software end to end, on my own, and ship it.</strong><br>
  Automation, web scraping at scale, local and on-prem AI, offensive security tooling, and desktop apps. Offline first wherever it is possible.
</p>

<p align="center">
  <a href="https://shreydadheech.tech"><img src="https://img.shields.io/badge/shreydadheech.tech-0A0A0A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://instagram.com/shreyanshdadheech"><img src="https://img.shields.io/badge/@shreyanshdadheech-0A0A0A?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://github.com/shreyanshdadheech?tab=repositories"><img src="https://img.shields.io/badge/repositories-0A0A0A?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-0A0A0A?style=flat&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-0A0A0A?style=flat&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Rust-0A0A0A?style=flat&logo=rust&logoColor=white">
  <img src="https://img.shields.io/badge/Node.js-0A0A0A?style=flat&logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/ffmpeg-0A0A0A?style=flat&logo=ffmpeg&logoColor=white">
  <img src="https://img.shields.io/badge/MCP-0A0A0A?style=flat&logo=anthropic&logoColor=white">
</p>

---

## Featured work

### [pc-build-skill](https://github.com/shreyanshdadheech/pc-build-skill) &nbsp;`Claude skill` `Hardware`

A Claude skill that coaches a first time builder from the boxes on the table to a working Windows desktop: where every cable goes, both front panel pin layouts, case fan hubs, BIOS settings, Windows 11 and troubleshooting by symptom. It reads photos of your own parts and the board's own manual, and stops you before the six mistakes that can actually damage something. Written from my own build, with my photos and diagrams.

### [ReelKit](https://github.com/shreyanshdadheech/reelkit) &nbsp;`Python` `ffmpeg` `Whisper` `Pillow`

Offline command line tools for short vertical video. Word timed captions in four styles, EBU R128 loudness normalisation to -14 LUFS, free stock image and b-roll search across Wikimedia, Openverse, NASA and the Internet Archive, and a checker that tells you what is wrong with a video before you post it. No API keys, no account, no subscription. Runs on CUDA or Apple silicon.

The interesting part: captions are drawn with Pillow and composited with ffmpeg `overlay` rather than the `ass` or `drawtext` filters, because many ffmpeg builds ship without libass and libfreetype. This approach works on every build and is identical across platforms.

### Ribonic &nbsp;`Tauri` `Rust` `Three.js` `TypeScript` `MCP`

A desktop application that turns a floor plan into a furnished 3D home. Ships with an MCP server exposing 23 tools, so an AI assistant can lay out walls, place furniture, set finishes, run a daylight study and render a walkthrough by itself. Related work: an on-prem voice AI stack, so the assistant runs without sending audio to the cloud.

### [CyberGPT](https://github.com/shreyanshdadheech/cybergpt) &nbsp;`TypeScript` `Bun` `Security`

An autonomous bug bounty framework: 28 specialist vulnerability agents (XSS, SQLi, SSRF, IDOR, auth, business logic, LLM security and more), a 10 phase state machine orchestrator, a credential vault, a Burp Suite bridge and browser driven dynamic testing. It profiles an app first, then deploys only the agents that fit the attack surface. Built the hard way, to actually understand the target before firing a payload.

### Technographic and lead intelligence suite &nbsp;`Python` `DNS` `async`

A set of focused tools that find the right companies and the right people from public signals, not stale scraped databases:

- **[sfmc-finder](https://github.com/shreyanshdadheech/sfmc-finder)** finds every company using Salesforce Marketing Cloud (ExactTarget) by scanning DNS at internet scale, NS delegation and CNAME fingerprints, across millions of domains with async resolution.
- **[email-pattern-finder](https://github.com/shreyanshdadheech/email-pattern-finder)** learns a company's email pattern from its own website, then produces ranked, verifiable guesses.
- **[salesforce-rfp-finder](https://github.com/shreyanshdadheech/salesforce-rfp-finder)**, **[salesforce-job-finder](https://github.com/shreyanshdadheech/salesforce-job-finder)** and **[appexchange-finder](https://github.com/shreyanshdadheech/appexchange-finder)** turn public procurement, hiring and app marketplace signals into clean lead lists.

### Outreach automation &nbsp;`Node.js` `Electron` `Supabase` `LLM`

- **[b2b-outreach-automation](https://github.com/shreyanshdadheech/b2b-outreach-automation)** scrapes contacts from 30+ directories, drafts AI email sequences and runs multi step campaigns with reply tracking.
- **[linkedin-outreach-automation](https://github.com/shreyanshdadheech/linkedin-outreach-automation)** is a macOS desktop app for human paced, LLM drafted LinkedIn outreach with hard safety limits (and an honest note on the real risks).

---

## Open source

Recent pull requests to projects I use. Each one reproduces the bug first, adds a regression test, and passes the project's own linters.

| Project | Pull request |
|---|---|
| [medplum/medplum](https://github.com/medplum/medplum) | [Linear-time reference check, 700 ms to 12 ms on large memberships (proposed fix, awaiting maintainer label)](https://github.com/medplum/medplum/issues/11862) |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [Fix a flaky CLI test caused by a log level leaking between tests](https://github.com/reflex-dev/reflex/pull/8315) |
| [encode/httpx](https://github.com/encode/httpx) | [`Headers.__eq__` returns False for non-iterable operands instead of raising](https://github.com/encode/httpx/pull/3928) |
| [jd/tenacity](https://github.com/jd/tenacity) | [`wait_chain` passes `retry_state` positionally](https://github.com/jd/tenacity/pull/795) |
| [theskumar/python-dotenv](https://github.com/theskumar/python-dotenv) | [`set_key` quotes values with line breaks, so the file is never corrupted](https://github.com/theskumar/python-dotenv/pull/781) |
| [hgrecco/pint](https://github.com/hgrecco/pint) | [Empty parentheses raise `DefinitionSyntaxError`, not `AssertionError`](https://github.com/hgrecco/pint/pull/2619) |
| [zerodha/pykiteconnect](https://github.com/zerodha/pykiteconnect) | [Remove the `six` dependency](https://github.com/zerodha/pykiteconnect/pull/263) |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | [Honor Global Privacy Control](https://github.com/unclecode/crawl4ai/pull/2707) |
| [speedyapply/JobSpy](https://github.com/speedyapply/JobSpy) | [Four scraper fixes: Indeed, Google, ZipRecruiter, HelloWork](https://github.com/speedyapply/JobSpy/pulls?q=is%3Apr+author%3Ashreyanshdadheech) |

---

## What I work with

**Languages** Python, TypeScript, JavaScript, Rust, Dart

**Web scraping and data** async DNS at scale (aiodns, uvloop), certificate transparency, Playwright and browser automation, Apify and Serper pipelines, bot-protection handling, structured CSV/JSON lead output

**Local and on-prem AI** Whisper for speech to text, Ollama and local LLMs, on-prem voice stacks, offline media pipelines, Groq

**AI agents and LLM** Model Context Protocol (MCP) servers, multi agent orchestration, LLM drafting gated by deterministic validators, retrieval and tool use

**Security** offensive security tooling, Burp Suite, nuclei, authenticated API testing, SSRF, IDOR, business logic and auth flaws, responsible disclosure

**Building** Tauri, Next.js, Three.js, FastAPI, Electron, Bun

**Infra** Cloudflare Workers, Vercel, Docker, Supabase, PostgreSQL, SQLite, Redis

---

## How I work

Offline first wherever it is possible. A tool that needs an account and a monthly fee to do something a 200 line script can do is a tool I will eventually replace.

Small, readable scripts over heavy frameworks. Most of what I ship is plain functions in plain files.

Understand before you attack, whether it is a codebase or a security target. Profile first, then act.

Verify rather than assume. Every number in anything I publish is checked against a primary source, and I say out loud what I could not confirm.

---

## Open to

Backend, automation, AI engineering, applied LLM and security tooling work. If you have a hard problem that needs someone who will build the whole thing and ship it, reach out through my <a href="https://shreydadheech.tech">website</a>.
