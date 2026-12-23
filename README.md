# HAMTool Build

This public repository does **not** contain HAMTool application source code. It only hosts the manually triggered GitHub Actions workflow that builds official release artifacts from the private source repository `IamKenae/Hamtool-Dev` and publishes them to `IamKenae/HAMTool`.

## Contents

- `.github/workflows/release.yml` — manual release build and publish workflow.
- `README.md` and `README.zh-CN.md` — documentation.

Do not copy application source code into this repository.

## How the workflow works

1. A maintainer starts **Build and Publish Release** through `workflow_dispatch` and enters a version in strict `vX.Y.Z` format (for example `v6.7.0`).
2. The `validate` job rejects any value that is not strict `vX.Y.Z` (leading `v`, three non-negative integers with no leading zeros).
3. The Linux, Windows, and two macOS Electron build jobs and the signed Android APK/AAB build job check out the matching tag from the private repository `IamKenae/Hamtool-Dev` with `SOURCE_REPO_TOKEN`. The source is checked out only on the ephemeral runner and is never committed to this public repository. macOS is built separately on `macos-15-intel` (x64) and `macos-latest` (arm64); each macOS job asserts that Node's `process.arch` matches its target, passes `HAMTOOL_TARGET_ARCH` and `--x64` or `--arm64` to the private build scripts, and after packaging runs the private checkout's `scripts/verify-electron-bytecode.cjs` against the packaged app.
4. Each platform stages its outputs and uploads them as workflow artifacts first. Desktop artifacts include `latest*.yml` update metadata and `.blockmap` files when produced by electron-builder; Android artifacts include the signed `.apk` and `.aab`. The two macOS jobs upload separate `release-macos-x64` and `release-macos-arm64` artifacts, each with its own `latest-mac.yml`.
5. Only after every build succeeds does the separate `publish` job run. It downloads artifacts into separate per-artifact directories (not with `merge-multiple`, so the two `latest-mac.yml` files cannot overwrite each other), then uses an inline Python step to merge the `files` lists from the x64 and arm64 `latest-mac.yml` files into one update metadata file while keeping the x64 metadata's top-level `path` and `sha512`. It confirms that two DMGs, two DMG blockmaps, and both macOS update-file entries are present before creating or updating the `vX.Y.Z` release in `IamKenae/HAMTool` with `RELEASE_GITHUB_TOKEN`. If any build fails, `publish` is skipped and nothing is published.

The workflow is triggered only by `workflow_dispatch`. It has no `push`, `pull_request`, `issues`, or scheduled triggers, so fork pull requests cannot execute it or access repository secrets.

## Required repository secrets

Add these under **Settings → Secrets and variables → Actions → Repository secrets** in `IamKenae/HAMTool-Build`. Never commit secrets or put them in workflow files.

| Secret | Where it is used | Minimum access / value |
| --- | --- | --- |
| `SOURCE_REPO_TOKEN` | Checkout steps in the `build` and `android` jobs only | Read-only access to contents and tags of `IamKenae/Hamtool-Dev` |
| `RELEASE_GITHUB_TOKEN` | `publish` job only | Read/write access to contents/releases of `IamKenae/HAMTool` only |
| `ANDROID_KEYSTORE_BASE64` | Android job keystore decode step only | Base64-encoded Android release keystore |
| `ANDROID_KEYSTORE_PASSWORD` | Android job only | Release keystore password |
| `ANDROID_KEY_PASSWORD` | Android job only | Key password for alias `key0` |

### Minimum token permissions

Use fine-grained personal access tokens restricted to one repository each:

- `SOURCE_REPO_TOKEN`: repository access `IamKenae/Hamtool-Dev` only; **Contents: Read-only** (`Metadata: Read-only` is included automatically). No write permission is needed.
- `RELEASE_GITHUB_TOKEN`: repository access `IamKenae/HAMTool` only; **Contents: Read and write** (`Metadata: Read-only` automatically) so the workflow can create or update releases and upload release assets. Do not grant access to `IamKenae/Hamtool-Dev` or `IamKenae/HAMTool-Build`; no `workflow` permission is required.

Classic tokens with the `repo` scope are broader than necessary. Prefer fine-grained tokens scoped to each target repository. Each secret is exposed only to the job or step that needs it, and workflow logs do not print secret values. The decoded Android keystore is written only to the runner temporary directory and is removed by a cleanup step.

## Android signing

The Android build expects keystore alias `key0`. Encode the release keystore as base64 (for example `base64 -w 0 release.jks` on Linux) and store the result as `ANDROID_KEYSTORE_BASE64`. Store the keystore and key passwords separately. Do not commit the keystore or passwords.

## Free hosted runners: conditions and use

The workflow uses only standard GitHub-hosted runners:

- `ubuntu-latest` — validation, Android build, publishing;
- `ubuntu-22.04` — Linux Electron packaging;
- `windows-2022` — Windows Electron packaging;
- `macos-15-intel` — macOS Electron packaging for Intel x64;
- `macos-latest` — macOS Electron packaging for Apple Silicon arm64.

Both macOS runners must match their target architecture because V8 bytecode is compiled and verified on the matching runner.

Standard GitHub-hosted runner usage is free for public repositories under GitHub's terms, subject to GitHub's acceptable-use rules and any platform-wide limits. No self-hosted runner is required. If this repository is made private, or larger or non-standard runners are used, GitHub may bill Actions minutes and artifact storage. Keep the repository public and keep the trigger limited to `workflow_dispatch` so untrusted pull requests cannot consume runners or reach secrets. Workflow artifacts are retained for 7 days to limit storage use.

## Usage

1. Add the five repository secrets above in `IamKenae/HAMTool-Build`.
2. Ensure the private source repository `IamKenae/Hamtool-Dev` has a matching tag `vX.Y.Z` and that its `package.json` version is `X.Y.Z`.
3. Open **Actions → Build and Publish Release → Run workflow**, enter the version exactly as `vX.Y.Z`, and run it.
4. Wait for validation, all platform builds, and publishing to succeed. If any build fails, fix the issue and dispatch a new run; `publish` only runs when all builds succeed.
5. Check the release assets (including `latest*.yml` and `.blockmap` files) at `https://github.com/IamKenae/HAMTool/releases`.

This public repository does not store application source or release credentials.
