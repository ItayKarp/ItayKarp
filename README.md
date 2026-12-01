<div align="center">
  <img src="assets/header.svg" width="100%" alt="Itay Karpov: Rust & systems engineer"/>
</div>

<p align="center">
  <a href="https://github.com/ItayKarp/VLC-Remake-GPUI"><img src="https://img.shields.io/badge/building-VLC--Remake--GPUI-ff7a45?style=flat-square&labelColor=0d1117" alt="building VLC-Remake-GPUI"/></a>
  <a href="https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3AItayKarp"><img src="https://img.shields.io/badge/contributing-zed--industries%2Fzed-7aa2f7?style=flat-square&labelColor=0d1117" alt="contributing to Zed"/></a>
  <img src="https://img.shields.io/badge/based_in-Israel-f7c948?style=flat-square&labelColor=0d1117" alt="based in Israel"/>
</p>

<div align="center">
  <img src="assets/terminal.svg" width="100%" alt="Terminal: whoami, now.toml, cargo build"/>
</div>

<br/>

## 🎬 VLC-Remake-GPUI

A desktop media player rebuilt from the ground up in Rust on **GPUI**, the GPU-accelerated UI framework behind the Zed editor, with **libVLC 4** for decoding. The goal is VLC's format coverage with a UI that is fast and actually nice to use.

<img src="assets/vlc-pipeline.svg" width="100%" alt="Video path: libVLC 4, Direct3D 11, shared texture, GPUI, window"/>

- On Windows, frames stay on the GPU: libVLC renders into a Direct3D 11 texture that GPUI paints directly, with no CPU copy.
- Runs on Windows, macOS and Linux (Wayland and X11), with CI covering each display server.
- Ships with its own [test media corpus](https://github.com/ItayKarp/VLC-Remake-GPUI-corpus) of synthetic media, subtitles, broken files and odd names.

→ [**ItayKarp/VLC-Remake-GPUI**](https://github.com/ItayKarp/VLC-Remake-GPUI)

## 🛠️ Upstream: Zed

Building the player meant patching GPUI, so the patches go back upstream:

| PR | What it does |
|---|---|
| [zed-industries/zed#67294](https://github.com/zed-industries/zed/pull/67294) | **gpui:** honor the YCbCr matrix and range of video surfaces, so HD video has correct colors on macOS |
| [zed-industries/zed#67345](https://github.com/zed-industries/zed/pull/67345) | **markdown_preview:** skip laying out root blocks far outside the viewport, so long documents scroll smoothly |

## 🏠 nokitay <sub><sup>`private` · in progress</sup></sub>

A household platform for chores, shared lists, recipes, budgets, documents and the smart home. It's a SwiftUI app backed by a fleet of Rust services, built with Bazel and deployed to Kubernetes.

<img src="assets/nokitay.svg" width="100%" alt="nokitay architecture"/>

- **Offline-first sync**: entities sync by area, with a change cursor and field-level last-writer-wins merges.
- **Security in the database**: Supabase JWTs (ES256 against the JWKS), and every query runs in a Postgres transaction scoped by row-level security.
- **Real devices**: Sensibo air conditioners through their cloud, and Switcher plugs over the local network. Both have fakes so tests and the kind cluster run without hardware.
- **Ops as code**: Jenkins and SonarQube for CI; Terraform, Ansible and Airflow for what runs where. Services build for arm64-musl.

## 📚 learnrust <sub><sup>`private`</sup></sub>

A hands-on Rust course I built for myself. It goes from the basics through HTTP servers and GPUI to writing an operating system. Each lesson is a crate of stubs and tests, and it ends with capstones that start from an empty folder. `cargo learn` opens the whole course in a GPUI app with an editor, a terminal and exams. One rule: **no AI** writes, fixes or reviews my Rust.

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,go,py,swift,ts,js&theme=dark" alt="Languages"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,redis,mongodb,fastapi,cloudflare&theme=dark" alt="Data and backend"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,terraform,ansible,jenkins,aws,linux,git&theme=dark" alt="Infra"/>
</p>

<p align="center">
  <sub>Also: <b>GPUI</b> · <b>Bazel</b> · <b>SonarQube</b> · <b>Airflow</b> · <b>LangChain / LangGraph</b> · <b>MCP</b> · <b>OpenAI / Gemini APIs</b></sub>
</p>

## 🤖 Earlier: AI & LLM work

Before going deep on Rust I built LLM apps: [AICampusAssistant](https://github.com/ItayKarp/AICampusAssistant), [Karpov's Agent](https://github.com/ItayKarp/Karpov-s-Agent), plus MCP servers and proxies, a Hebrew OCR hackathon project and FastAPI backends.

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ItayKarp/ItayKarp/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ItayKarp/ItayKarp/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/ItayKarp/ItayKarp/output/github-contribution-grid-snake-dark.svg" width="100%"/>
</picture>
