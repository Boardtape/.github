<p align="center">
  <a href="https://boardtape.org"><img src="https://raw.githubusercontent.com/Boardtape/.github/main/profile/tagline-card.png" alt="The words &quot;Bring the show home.&quot; and &quot;A free, open-source archiver for DJ sets, concerts, festival streams, and radio sessions.&quot;, beside a pixel-art living room with a turntable and a concert on its screen."></a>
</p>

<div align="center">
  <p>
    <a href="https://boardtape.org"><strong>Website</strong></a> ·
    <a href="https://docs.boardtape.org"><strong>Documentation</strong></a> ·
    <a href="https://github.com/Boardtape/boardtape"><strong>Source</strong></a> ·
    <a href="https://github.com/Boardtape/boardtape/discussions"><strong>Discussions</strong></a>
  </p>
</div>

**Boardtape** is an open-source, self-hosted archiver for live performances: DJ sets, concerts, festival streams and radio sessions.

- **Ingest** recordings from YouTube, one at a time or by subscribing to a playlist or channel, or import `.m4a` files that yt-dlp has downloaded.
- **Add chapters** from the recording itself, a CUE file, or a 1001tracklists page through a bookmarklet, and correct them in the chapter editor.
- **Publish** tagged `.m4a` files with embedded chapters, a `.cue` file and cover art to your own library folder.
- **Notify** Music Assistant, or any service that takes a webhook, when the library changes.

## Status

**Boardtape is a pre-release: for testing on a network you trust, not yet for real use.** The plugin SDK is unstable, so don't build plugins against it yet. The [core README](https://github.com/Boardtape/boardtape#readme) names the current version, and the [changelog](https://github.com/Boardtape/boardtape/blob/main/CHANGELOG.md) lists what changed and the known limitations.

## Install

| Route | For |
| :--- | :--- |
| [Home Assistant](https://github.com/Boardtape/home-assistant-app#install) | Home Assistant OS, beside Music Assistant |
| [Docker Compose](https://docs.boardtape.org/users/how-to/install-docker-compose/) | A home server or NAS with Docker |
| [Docker without Compose](https://docs.boardtape.org/users/how-to/install-docker/) | Docker, with the container run your own way |
| [PyPI](https://docs.boardtape.org/users/how-to/install-pypi/) | A machine without containers, with Python 3.12 or later |

## Repositories

| Repository | Contents | Licence |
| :--- | :--- | :--- |
| [`boardtape`](https://github.com/Boardtape/boardtape) | The server, web UI, command line, bookmarklet and plugin SDK | AGPL-3.0-or-later; the SDK is Apache-2.0 |
| [`home-assistant-app`](https://github.com/Boardtape/home-assistant-app) | The Boardtape app for Home Assistant | AGPL-3.0-or-later |
| [`docs.boardtape.org`](https://github.com/Boardtape/docs.boardtape.org) | The documentation site | MIT |
| [`boardtape.org`](https://github.com/Boardtape/boardtape.org) | The website | MIT |
| [`.github`](https://github.com/Boardtape/.github) | This page, and the community files the other repositories share | MIT |

The Boardtape name and logomark remain project identity marks.

## Help and contributing

- **Questions and ideas:** [Discussions](https://github.com/Boardtape/boardtape/discussions)
- **Bugs:** [open an issue](https://github.com/Boardtape/boardtape/issues/new/choose)
- **Security problems:** [report them privately](https://github.com/Boardtape/boardtape/security/advisories/new), never in a public issue
- **Contributing:** start with the [contributing guide](https://github.com/Boardtape/boardtape/blob/main/CONTRIBUTING.md)
