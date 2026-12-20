# What is different in `echo-refined`?

`xtrinmo/echo-refined` is a personal refinement mirror of the open-source
[Echo Music](https://github.com/EchoMusicApp/Echo-Music) Android app. It exists to test and
keep small, focused refinements on top of upstream while preserving the full upstream feature
set (ad-free streaming, offline downloads, synced lyrics, Echo Find, Liquid Glass UI).

## Purpose

- Keep a buildable snapshot of upstream with documentation fixes and small code-quality
  cleanups (stale TODOs, build/setup instructions, identity/branding clarity).
- Act as a staging ground for xtrinmo's personal UI/UX experiments before anything is proposed
  upstream.

## Differences from upstream

- Root `README.md` and `SETUP.md` carry a clear mirror notice and clone this repository.
- Stale upstream TODO markers in `LayerBackdrop.kt` and `YouTube.kt` were replaced with
  documented known limitations (see `docs/KNOWN_LIMITATIONS.md`).
- Repository description/identity set to the personal mirror so it is not confused with the
  official Echo Music repository.
- Everything else (application ID `echo.music.iad1tya`, GPL-3.0 license, upstream credits,
  extensions, and dependency versions) tracks upstream.

## Upstream attribution

All original work belongs to the Echo Music contributors. Upstream project:
<https://github.com/EchoMusicApp/Echo-Music>. Discord, extensions (`320kbs-extension`,
`lossless-extension`), and official APKs are served by the upstream project, not this mirror.
