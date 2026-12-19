# htreporter-version

HT-Reporter version pointer: `version.csv` names the minimum app version.
The release process updates it on each release.

## CI

CI (`.github/workflows/ci.yml`, job `version-csv`) checks `version.csv` on
every pull request and every push to `main`: exactly one `min_version,X.Y.Z`
line, LF line endings, a final newline and nothing else. The check is
`scripts/check_version_csv.py` (standard library only), with its tests beside
it.
