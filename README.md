# htreporter-version

HT-Reporter version pointer: `version.csv` names the minimum app version.
The release process updates it on each release.

## CI

This repository has no CI, on purpose. It holds only the version pointer that
the app reads (`version.csv`) and no code, so there is nothing to build or
test. Changes to `main` are protected by the organisation's rules for
version-pointer repositories.
