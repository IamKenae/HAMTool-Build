# HAMTool 构建仓库

本公开仓库**不包含** HAMTool 应用源码，仅托管通过手动触发从私有源码仓库 `IamKenae/Hamtool-Dev` 构建正式发布产物并发布到 `IamKenae/HAMTool` 的 GitHub Actions 工作流。

## 仓库内容

- `.github/workflows/release.yml` — 手动触发的发布构建与发布工作流。
- `README.md` 与 `README.zh-CN.md` — 使用说明。

请勿将应用源码复制到本仓库。

## 工作流执行流程

1. 维护者在 Actions 中手动触发 **Build and Publish Release**（`workflow_dispatch`），输入严格 `vX.Y.Z` 格式的版本号（例如 `v6.7.0`）。
2. `validate` job 拒绝任何不符合严格 `vX.Y.Z` 格式的输入（必须以 `v` 开头，由三个非负整数组成且不允许前导零）。
3. Linux、Windows、两个 macOS Electron 构建 job 以及 Android 签名 APK/AAB 构建 job 使用 `SOURCE_REPO_TOKEN` 从私有仓库 `IamKenae/Hamtool-Dev` 检出对应 tag。源码只存在于临时 runner 上，绝不会提交到本公开仓库。macOS 分别使用 `macos-15-intel`（x64）和 `macos-latest`（arm64）构建；每个 macOS job 都会断言 Node 的 `process.arch` 与目标架构一致，向私有构建脚本传递 `HAMTOOL_TARGET_ARCH` 和 `--x64` 或 `--arm64`，并在打包后调用私有检出源码中的 `scripts/verify-electron-bytecode.cjs` 校验打包应用中的 V8 字节码。
4. 各平台先把产物整理并上传为 workflow artifact。桌面端产物包含 electron-builder 生成的 `latest*.yml` 更新元数据和 `.blockmap` 文件（如有）；Android 产物包含签名后的 `.apk` 和 `.aab`。两个 macOS job 分别上传 `release-macos-x64` 和 `release-macos-arm64` artifact，各自带有独立的 `latest-mac.yml`。
5. 只有所有构建全部成功后，独立的 `publish` job 才会运行。它按 artifact 分目录下载全部产物（不启用 `merge-multiple`，避免两个 `latest-mac.yml` 互相覆盖），然后通过内联 Python 步骤把 x64 与 arm64 两份 `latest-mac.yml` 的 `files` 列表合并为一份更新元数据，并保留 x64 元数据的顶层 `path` 和 `sha512`。确认两份 DMG、两个 DMG blockmap 以及两条 macOS 更新文件条目同时存在后，才使用 `RELEASE_GITHUB_TOKEN` 在 `IamKenae/HAMTool` 创建或更新 `vX.Y.Z` Release 并上传附件。任一平台构建失败时，`publish` 会被跳过，不会发布任何内容。

本工作流仅由 `workflow_dispatch` 触发，没有 `push`、`pull_request`、`issues` 或定时触发，因此来自 fork 的 PR 无法运行它或读取仓库 secrets。

## 需要配置的仓库 secrets

在 `IamKenae/HAMTool-Build` 的 **Settings → Secrets and variables → Actions → Repository secrets** 中添加以下 secrets。切勿提交 secret 或将其写入工作流文件。

| Secret | 使用位置 | 最低权限 / 值 |
| --- | --- | --- |
| `SOURCE_REPO_TOKEN` | 仅 `build` 与 `android` job 的 checkout 步骤 | 对 `IamKenae/Hamtool-Dev` 的 contents 与 tags 只读权限 |
| `RELEASE_GITHUB_TOKEN` | 仅 `publish` job | 仅对 `IamKenae/HAMTool` 的 contents/releases 读写权限 |
| `ANDROID_KEYSTORE_BASE64` | 仅 Android job 的 keystore 解码步骤 | Android 发布签名 keystore 的 Base64 内容 |
| `ANDROID_KEYSTORE_PASSWORD` | 仅 Android job | 发布 keystore 密码 |
| `ANDROID_KEY_PASSWORD` | 仅 Android job | alias 为 `key0` 的密钥密码 |

### Token 最低权限建议

建议为两个 token 分别使用仅授权单个仓库的 fine-grained personal access token：

- `SOURCE_REPO_TOKEN`：仅授权访问 `IamKenae/Hamtool-Dev`；权限为 **Contents: Read-only**（自动包含 `Metadata: Read-only`），不需要任何写权限。
- `RELEASE_GITHUB_TOKEN`：仅授权访问 `IamKenae/HAMTool`；权限为 **Contents: Read and write**（自动包含 `Metadata: Read-only`），用于创建或更新 Release 及上传附件。不要授权 `IamKenae/Hamtool-Dev` 或 `IamKenae/HAMTool-Build`，也不需要 `workflow` 权限。

带 `repo` scope 的 classic token 权限范围更大，不建议使用。请优先使用分别限定到目标仓库的 fine-grained token。每个 secret 只会注入真正需要它的 job 或步骤，工作流日志不会输出 secret 值。解码后的 Android keystore 仅写入 runner 临时目录，并在结束时由清理步骤删除。

## Android 签名

Android 构建固定使用 keystore alias `key0`。将发布 keystore 转为 Base64（Linux 可使用 `base64 -w 0 release.jks`）后保存为 `ANDROID_KEYSTORE_BASE64`，并分别保存 keystore 密码和密钥密码。不要提交 keystore 或密码。

## 免费托管 runner 的条件与使用

工作流仅使用 GitHub 标准托管 runner：

- `ubuntu-latest` — 版本校验、Android 构建、发布；
- `ubuntu-22.04` — Linux Electron 打包；
- `windows-2022` — Windows Electron 打包；
- `macos-15-intel` — macOS Electron 打包（Intel x64）；
- `macos-latest` — macOS Electron 打包（Apple Silicon arm64）。

两个 macOS runner 必须与目标架构匹配，因为 V8 字节码需要在对应架构的 runner 上编译和校验。

按照 GitHub 条款，公开仓库使用标准 GitHub 托管 runner 免费，但需遵守 GitHub 的可接受使用政策以及平台整体限制。无需自建 self-hosted runner。如果本仓库改为私有，或使用更大规格、非标准 runner，GitHub 可能会计费 Actions 分钟数和 artifact 存储。请保持仓库公开，并将触发方式限制为 `workflow_dispatch`，避免不受信任的 PR 消耗 runner 或接触 secrets。workflow artifact 保留 7 天以控制存储占用。

## 使用步骤

1. 在 `IamKenae/HAMTool-Build` 中添加上述五个仓库 secrets。
2. 确认私有源码仓库 `IamKenae/Hamtool-Dev` 存在对应的 `vX.Y.Z` tag，且其 `package.json` 版本为 `X.Y.Z`。
3. 打开 **Actions → Build and Publish Release → Run workflow**，按严格 `vX.Y.Z` 格式输入版本号并运行。
4. 等待版本校验、所有平台构建和发布全部成功。若任一构建失败，请修复后重新触发；只有所有构建成功时 `publish` 才会运行。
5. 在 `https://github.com/IamKenae/HAMTool/releases` 检查 Release 附件（包括 `latest*.yml` 与 `.blockmap` 文件）。

本公开仓库不保存应用源码或发布凭据。
