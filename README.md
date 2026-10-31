# Jorcord builds

This repository only hosts the **built binaries** of [Jorcord](https://jorcord.duckdns.org) and the **GitHub Actions workflow** that produces them.
It contains no source code: the workflow checks the (private) source out at build time, builds every platform and attaches the results to a
[release](../../releases) here.

**To download Jorcord, use https://jorcord.duckdns.org/download** (it picks the right file for your device). The same files are listed on this
repo's Releases page, together with `SHA256SUMS.txt`:

```
sha256sum -c SHA256SUMS.txt --ignore-missing
```

The Docker image for self-hosting is published as `ghcr.io/hishamabulfeilat/jorcord-server`.

## For the maintainer

* Build and publish: Actions > **Build release** > Run workflow > `version` (for example `1.7.1`; the source tag `v1.7.1` must exist and all package versions must match).
  Untick `publish` for a dry run. An API trigger is also available: `repository_dispatch` type `release` with `client_payload.version`.
* Secrets (Settings > Secrets and variables > Actions): `SOURCE_TOKEN` (required, fine-grained PAT, Contents: read-only on the source repo) plus the signing secrets
  (`ANDROID_*`, `TAURI_SIGNING_*`, `APPLE_*`, `IOS_*`, `WINDOWS_*`, `AZURE_*`, `TRUSTED_SIGNING_*`, all optional). Optional variable `SOURCE_REPO` (default `HishamAbulfeilat/Jorcord`).
* Full setup guide: `docs/PUBLIC_BUILDS_SETUP.md` in the source repository.
* Logs of this repo are public. The workflow never prints source files or secrets, but a failing compiler can quote lines of code in its error output (accepted risk;
  keep failing runs rare: use dry runs, and delete a failed run's logs under Actions > the run > Delete if needed).
* Settings to keep: Actions > General > Fork pull request workflows > "Require approval for all outside collaborators"; do not add other workflows or `pull_request` triggers.
