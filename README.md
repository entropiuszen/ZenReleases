# ZenReleases

Public download host for [Zen Bassmasters](https://zenbassmasters.com) games.

**This repository contains no source code.** It exists only to host build artifacts on the
Releases tab, and its contents are the binaries themselves.

## Why it exists

The games are developed in private repositories, but their download pages are public. A
GitHub release asset inherits the visibility of the repository it lives in, so a public
page linking to a private repository's release gives every visitor a 404.

The usual fix is to serve the builds from the GitHub Pages site itself, and most of the
games do exactly that. GitHub Pages caps a published site at 1 GB, though, and the largest
games are at or past that on their own. Those publish here instead: no size ceiling, no
Pages bandwidth cost, and the source stays private.

## What is here

| Project | Download page |
|---|---|
| ZenTrek | https://entropiuszen.github.io/ZenTranscend/ |
| ZenInSpace | https://entropiuszen.github.io/ZeninSpace/ |
| ZenTheMagish | https://entropiuszen.github.io/ZenTheMagish/ |

Releases are tagged `<project>-<build>`, for example `zentrek-build-1`. Use the project's
download page above rather than browsing the tags — it always points at the current build
and explains what changed.

## Licence

The builds published here are **not** open source. Each is licensed for personal,
non-commercial use under the terms in its own project, and all commercial rights are
reserved. See the project's download page.

Reporting a security problem: **security@zenbassmasters.com**. Please do not open a public
issue.
