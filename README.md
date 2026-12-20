# rdna-boosts-build

Windows x64 builds of [stew675/llama-cpp-rdna-boosts](https://github.com/stew675/llama-cpp-rdna-boosts), targeting **gfx1200** (RDNA 4, e.g. Radeon RX 9000 series).

Windows x64 构建版，来自 [stew675/llama-cpp-rdna-boosts](https://github.com/stew675/llama-cpp-rdna-boosts)，目标 GPU 为 **gfx1200**（RDNA 4，如 Radeon RX 9000 系列）。

## Release Contents / 发布内容

Each release provides two archives:

每次发布包含两个压缩包：

| Archive | Contents |
| --- | --- |
| `rdna-boosts-<tag>-windows-x64-gfx1200-app.7z` | `llama-server.exe`, `llama-bench.exe`, `llama-cli.exe` and their DLLs, `LICENSE`, `release.json` |
| `rdna-boosts-<tag>-windows-x64-gfx1200-rocm.7z` | ROCm / TheRock runtime (ROCm DLLs, rocblas, hipblaslt) |

## Usage / 使用说明

**First time:** download both the `app` and `rocm` archives and extract them **into the same folder**.

**首次使用**：请下载 `app` 和 `rocm` 两个压缩包，解压到**同一个文件夹**内。

**Later updates:** only the `app` archive needs to be re-downloaded and extracted over the same folder — the `rocm` runtime rarely changes.

**以后更新**：只需重新下载 `app` 包并解压覆盖到同一文件夹即可——`rocm` 运行时很少变动。

## Verifying Downloads / 校验下载

Each archive has a matching `.sha256` file. Verify with:

每个压缩包都附带 `.sha256` 校验文件，可用以下命令校验：

```powershell
Get-FileHash .\rdna-boosts-<tag>-windows-x64-gfx1200-app.7z -Algorithm SHA256
```

## Building / 构建

Trigger the **Build RDNA Boosts for Windows** workflow manually (`workflow_dispatch`) with a boost release tag. It checks out the tag, applies the release patches on top of the pinned llama.cpp base (verified by Git tree hash), builds with the TheRock ROCm 10.2 SDK and clang for `gfx1200`, then packages and publishes both archives.

手动触发 **Build RDNA Boosts for Windows** workflow（`workflow_dispatch`），填入 boost 的 release tag 即可。流程：拉取该 tag → 在固定的 llama.cpp base 上应用补丁（用 Git tree 哈希校验）→ 用 TheRock ROCm 10.2 SDK + clang 编译 `gfx1200` 目标 → 打包发布两个压缩包。
