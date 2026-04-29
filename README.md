# Fichero releases

This repository hosts the public **download artifacts** for [Fichero](https://github.com/dtubb/fichero) — the macOS document library and AI workflow tool.

The source code lives at [dtubb/fichero](https://github.com/dtubb/fichero). This repository is a thin distribution layer: DMG downloads and the Sparkle auto-update feed.

## Latest release

See the [GitHub Releases page](https://github.com/dtubb/fichero-releases/releases) for downloadable DMGs.

## Auto-update feed

Sparkle (the auto-update framework Fichero uses) reads `appcast.xml` from this repository's `main` branch:

```
https://raw.githubusercontent.com/dtubb/fichero-releases/main/appcast.xml
```

When you launch Fichero, it polls this feed daily and offers to update if a newer version is published.

## Verifying releases

Each DMG is signed by:

1. **Apple's Developer ID Application** certificate registered to Daniel Tubb (Team `QAPB6CWYR6`), and notarized by Apple's Notary Service.
2. **Sparkle EdDSA public key** baked into Fichero — so the auto-update process verifies new versions came from the same author.

Sparkle public key fingerprint:

```
z3UPbmGi74NGSqTQL25E2WFD1yulIzYRvtDitbIZvNY=
```

## Versioning

Fichero uses calendar versioning: `YYYY.MM.DD` (e.g. `2026.04.29`). Pre-1.0 builds are tagged Alpha. See the source repo's [CHANGELOG.md](https://github.com/dtubb/fichero/blob/main/CHANGELOG.md) for what's in each release.
