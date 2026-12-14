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

**Boardtape** is an open-source project building the archive and ingestion pipeline for live performance audio—built for DJ sets, concerts, festival streams, and radio sessions. Nothing here is usable end to end yet.

### Planned for v0.1

* `import-dir`, setlists, chapters, `CUE`, browser handoff, tags, artwork, and publishing.

---

## Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[`boardtape/boardtape`](https://github.com/boardtape/boardtape)** | Core self-hosted engine, CLI, FastAPI server, embedded Web UI, and `boardtape-sdk` | `AGPL-3.0-or-later` |
| **[`boardtape/boardtape.org`](https://github.com/boardtape/boardtape.org)** | Static marketing site and project overview deployed at [boardtape.org](https://boardtape.org) | `MIT` / Public |
| **[`boardtape/.github`](https://github.com/boardtape/.github)** | Organization profile | No license |

---

## Status

Boardtape is currently in Phase 0 (bootstrap). Nothing is usable end to end yet. Docker Compose images currently serve only a health check and a placeholder page. The plugin SDK is 0.x and unstable. See the [Run with Docker Compose](https://github.com/boardtape/boardtape#run-with-docker-compose) section in the core repository for the current Phase 0 deployment scaffold.
