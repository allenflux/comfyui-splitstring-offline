# SplitString

简体中文 · [English](README.en.md)

## 简介

按连续两个换行符拆分文本，将前 12 段依次送到独立的字符串端口。

**主要功能**

- 以空行分隔多段文本
- 按原文顺序提供最多 12 个独立的 `STRING` 输出

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>按段落拆分分镜提示词</summary>

把每个镜头的提示词写成一段，段落之间留一个空行。节点按连续两个换行符拆分文本，前十二段各有一个独立输出，可分别接入编码器。

相关节点　[Split String](#node-1)

![按段落拆分分镜提示词](docs-cn/art/workflow.svg)

![Split String 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>提取中间段落</summary>

按空行拆分三段文字，读取第二个输出端口。

示例节点　[Split String](#node-1)

![提取中间段落](docs-cn/art/node-001.svg)

</details>

<details>
<summary>将多行文本拆分为独立输出</summary>

![将多行文本拆分为独立输出](assets/screenshot.png)

</details>

## ComfyUI 工作流

[提取中间段落 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/094-paragraph-split.json)

预览文本应包含 `willow`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-splitstring-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Split String`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Split String</summary>

工作流标识 `Split String`　·　菜单 `sd`

![Split String · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `STRING` | `STRING` | 文本 |
| 输出 3 | `STRING` | `STRING` | 文本 |
| 输出 4 | `STRING` | `STRING` | 文本 |
| 输出 5 | `STRING` | `STRING` | 文本 |
| 输出 6 | `STRING` | `STRING` | 文本 |
| 输出 7 | `STRING` | `STRING` | 文本 |
| 输出 8 | `STRING` | `STRING` | 文本 |
| 输出 9 | `STRING` | `STRING` | 文本 |
| 输出 10 | `STRING` | `STRING` | 文本 |
| 输出 11 | `STRING` | `STRING` | 文本 |
| 输出 12 | `STRING` | `STRING` | 文本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-splitstring-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-SplitString](https://github.com/brayevalerien/ComfyUI-SplitString.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
