<div align="center">
  <img src="app-icon.svg" width="128" alt="NODAYSIDLE Cascade V4 icon">
  <h1>NODAYSIDLE Cascade V4</h1>
  <p><strong>Turn one software idea and one locked preset into five agent-ready contracts and a buildable starter kit.</strong></p>
  <p>Local-first compiler + Claude Sonnet 5.5 review, repair, and kit-build verification loop. It actually works.</p>

  <p>
    <a href="https://github.com/nodaysidle/nodaysidle-cascade-v4/releases/tag/v4.0.0"><img src="https://img.shields.io/badge/release-v4.0.0-FFD60A?style=flat-square&labelColor=1f2328" alt="Release v4.0.0"></a>
    <img src="https://img.shields.io/badge/Arch%20%2F%20Wayland%20%2F%20Hyprland-native-1f2328?style=flat-square&logo=archlinux&logoColor=1793d1" alt="Arch / Wayland / Hyprland">
    <img src="https://img.shields.io/badge/Tauri-2-FFC131?style=flat-square&logo=tauri&logoColor=black" alt="Tauri 2">
    <img src="https://img.shields.io/badge/telemetry-none-4c8c6b?style=flat-square" alt="No telemetry">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT">
  </p>
</div>

![NODAYSIDLE Cascade V4 running on Omarchy (Arch Linux + Wayland + Hyprland)](docs/assets/hero.png)

## Try it

- Paste a software idea, pick one of five locked presets (GTK4 desktop, Hyprland/Waybar module, Tauri 2 desktop, Astro web, Android Kotlin Compose).
- Click Generate and watch the compile, review, repair and re-review loop run.
- Export the packet: five contracts (`PRD.md`, `ARD.md`, `TRD.md`, `TASKS.md`, `AGENTS.md`) plus a real starter `kit/` and a `blueprint.json` with SHA-256 hashes of everything.

## Install

Download the Arch package (4.7 MiB) from the [v4.0.0 release](https://github.com/nodaysidle/nodaysidle-cascade-v4/releases/tag/v4.0.0), check it, and install:

```sh
sha256sum -c --ignore-missing SHA256SUMS
sudo pacman -U nodaysidle-cascade-v4-4.0.0-1-x86_64.pkg.tar.zst
```

A Linux tarball (5.2 MiB) and a Debian/Ubuntu `.deb` (5.3 MiB) are on the same release page. Or build from source:

```sh
git clone https://github.com/nodaysidle/nodaysidle-cascade-v4.git
cd nodaysidle-cascade-v4
npm install
bash scripts/install-linux-app.sh
```

Keys: enter your `DEEPSEEK_API_KEY`, `TYPESAFE_API_KEY` and `ANTHROPIC_API_KEY` in the app (or export them for the CLI). They are held in memory only and never written to disk, logs, or exported packets. Without them, generation cannot run — the deterministic compiler alone cannot write the blueprint.

Verify it works:

```bash
nodaysidle-cascade-v4 --version
```

## How it works

```text
idea + preset + options
  -> local input validation & capability intent check
  -> TypeSafe Jev preflight (viability, preset fit)
  -> one DeepSeek Responses request (strict JSON schema blueprint)
  -> deterministic normalization & project graph (owners, contracts, phases, tasks)
  -> render 5 Markdown contracts + starter kit/ + SHA-256 ledger
  -> Claude Sonnet 5.5 review (10-point audit brief, exact-quote verification)
  -> surgical repair if blocking findings, kit rebuild in a temp dir, re-review (up to 3 rounds)
  -> verdict: Agent-ready (reviewed, 0 blocking) — recorded in blueprint.json
```

Open your coding agent in the exported folder, hand it [`docs/PROMPT.md`](docs/PROMPT.md), and it executes `TASKS.md` phase by phase without guessing stack choices, file paths, or screen layouts. Any exported packet can be re-verified and rebuilt byte-for-byte offline with `cascade verify --packet`.

## Privacy

| | |
| --- | --- |
| Storage | Local files you choose; exported packets are yours |
| Account | None |
| Telemetry | None |
| Network | Only to providers you choose, with your own keys: DeepSeek, TypeSafe Jev, Anthropic (Claude Sonnet 5.5) |
| Keys | Yours, held in memory only, never written to disk, logs, or exported packets |
| Packets | Deterministic and re-verifiable offline; repair edits are recorded in `blueprint.json` |

## Known limits

- Arch Linux / Omarchy (Wayland + Hyprland) is the tested target; the `.deb` is provided but other distributions are less tested.
- Generation needs all three API keys; without them nothing is generated.
- The review loop caps at 3 repair rounds; a packet that still has blocking findings ships as Not ready, with the exact findings listed.

## Documentation

- [docs/PROMPT.md](docs/PROMPT.md) — the prompt to hand your coding agent in an exported packet
- [docs/](docs/) — handoff, audit brief, and design docs

## License

[MIT](LICENSE)
