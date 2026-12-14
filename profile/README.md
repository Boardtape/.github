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
    <img src="https://img.shields.io/badge/Python-3.12%2B-12150B?style=flat-square" alt="Python 3.12+" />
    <img src="https://img.shields.io/badge/Self--Hosted-Docker%20%7C%20Local-12150B?style=flat-square" alt="Self-Hosted: Docker or Local" />
    <img src="https://img.shields.io/badge/Status-Active%20Development-1B55DA?style=flat-square" alt="Status: Active Development" />
    <img src="https://img.shields.io/badge/License-AGPL--3.0--or--later-A5A5A5?style=flat-square" alt="License: AGPL-3.0-or-later" />
  </p>
</div>

---

## About Boardtape

**Boardtape** is an open-source, self-hosted archive and ingestion pipeline for live performance audio—built for DJ sets, concerts, festival streams, and radio sessions.

Boardtape is still in Phase 0 bootstrap mode, so nothing is usable end to end yet. The v0.1 plan covers `import-dir`, setlists, chapters, `.cue` sheets, browser handoff, tags, artwork, and publishing. Plugin interfaces are 0.x and unstable.

### Core Capabilities

* **Planned v0.1 ingest flow:** `import-dir`, setlists, chapters, `.cue` sheets, browser handoff, tags, artwork, and publishing are planned for v0.1.
* **Phase 0 deployment scaffolding:** Docker Compose images only serve a health check and a placeholder page; see [Run with Docker Compose](https://github.com/boardtape/boardtape#run-with-docker-compose).
* **Unstable plugin interfaces:** The plugin SDK and extension interfaces remain 0.x and unstable.

---

## Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[`boardtape/boardtape`](https://github.com/boardtape/boardtape)** | Core self-hosted engine, CLI, FastAPI server, embedded Web UI, and `boardtape-sdk` | `AGPL-3.0-or-later` |
| **[`boardtape/boardtape.org`](https://github.com/boardtape/boardtape.org)** | Static marketing site and project overview deployed at [boardtape.org](https://boardtape.org) | `MIT` / Public |
| **[`boardtape/.github`](https://github.com/boardtape/.github)** | Organization profile | No license |

---

## Status

Boardtape is currently in Phase 0 (bootstrap). Nothing is usable end to end yet, and the plugin SDK is 0.x and unstable. See the [Run with Docker Compose](https://github.com/boardtape/boardtape#run-with-docker-compose) section in the core repository for the current Phase 0 deployment scaffold.
