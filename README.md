<div align="center">
  <a href="https://boardtape.org">
    <img src="./readme-hero.png" alt="Boardtape — Own your live sets. Not nameless MP3s." width="100%" />
  </a>

  <p>
    <a href="https://boardtape.org"><strong>Website</strong></a> ·
    <a href="https://github.com/boardtape/boardtape"><strong>Core Engine</strong></a> ·
    <a href="https://github.com/boardtape/boardtape/tree/main/docs"><strong>Documentation</strong></a> ·
    <a href="https://github.com/boardtape/boardtape/discussions"><strong>Discussions</strong></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/License-AGPL--3.0--or--later-1B55DA?style=flat-square" alt="License: AGPL-3.0-or-later" />
    <img src="https://img.shields.io/badge/Python-3.12%2B-12150B?style=flat-square" alt="Python 3.12+" />
    <img src="https://img.shields.io/badge/Self--Hosted-Docker%20%7C%20Local-12150B?style=flat-square" alt="Self-Hosted: Docker or Local" />
    <img src="https://img.shields.io/badge/Status-Active%20Development-1B55DA?style=flat-square" alt="Status: Active Development" />
  </p>
</div>

---

## About Boardtape

**Boardtape** is an open-source, self-hosted archive and ingestion pipeline for live performance audio—built for DJ sets, concerts, festival streams, and radio sessions.

Instead of leaving multi-hour sets trapped in opaque, untagged files, Boardtape turns raw captures and existing libraries into structured, portable archives with embedded chapter markers, `.cue` sheets, rich metadata tags, and cover artwork—ready for local media servers and offline players.

### Core Capabilities

* **Structured Ingest & Import:** Capture live sets or import existing local directories (`import-dir`) with deterministic file organization and safe atomic writes.
* **Tracklists, Chapters & CUE Sheets:** Pair recordings with setlists—including browser-initiated tracklist handoffs—to generate embedded audio chapters and standard `.cue` files.
* **Homelab & Zero-Docker Deployment:** Run via `docker compose up` (`amd64` / `arm64`) on your home server or locally on macOS, Linux, and Windows via `uv tool install boardtape` and `boardtape serve`.
* **Extensible Plugin Architecture:** Extend sources, setlist providers, storage targets, and player integrations through the typed **`boardtape-sdk`**.

---

## Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[`boardtape/boardtape`](https://github.com/boardtape/boardtape)** | Core self-hosted engine, CLI, FastAPI server, embedded Web UI, and `boardtape-sdk` | `AGPL-3.0-or-later` |
| **[`boardtape/boardtape-site`](https://github.com/boardtape/boardtape-site)** | Static marketing site and project overview deployed at [boardtape.org](https://boardtape.org) | `MIT` / Public |
| **[`boardtape/.github`](https://github.com/boardtape/.github)** | Organization profile, community health files, and shared repository templates | `CC0-1.0` |

*(Update the marketing repo link above if you named it `www` or `site`.)*

---

## Quick Start

Boardtape is currently in active early development (`v0.1` foundation). Once published, you can run it locally without Docker or deploy it on your homelab:

```bash
# Option 1: Zero-Docker local install
uv tool install boardtape
boardtape serve

# Option 2: Homelab container stack
docker compose up -d
