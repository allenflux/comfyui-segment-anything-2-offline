# Segment Anything 2

简体中文 · [English](README.en.md)

## 简介

用 SAM 2 从单张图或视频里分离目标，支持自动分割、坐标提示和视频追踪。

**主要功能**

- 自动生成分割蒙版和目标边界框
- 在指定帧上为不同目标标注正负采样点
- 将 Florence2 的检测结果转为分割坐标

<details>
<summary>常用参数的可选值</summary>

- [(Down)Load SAM2Model](docs-cn/ports-01.md#node-1) · `precision`  
  `fp16` · `bf16` · `fp32`

</details>

<a name="catalog"></a>

[查看全部 6 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>跟踪主体并修正逐帧遮罩</summary>

在视频首帧用点标记要跟踪的主体，逐帧生成遮罩。遇到遮挡或跟踪偏移时，可以在出错的帧补点，引导模型重新识别目标。

相关节点　[(Down)Load SAM2Model](docs-cn/ports-01.md#node-1) · [Sam2VideoSegmentationAddPoints](docs-cn/ports-01.md#node-6) · [Sam2VideoSegmentation](docs-cn/ports-01.md#node-5)

![跟踪主体并修正逐帧遮罩](docs-cn/art/workflow.svg)

![(Down)Load SAM2Model 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>计算检测框中心点</summary>

选择索引 `0` 的检测框 `[8, 12, 40, 44]`，计算中心点坐标。

示例节点　[Florence2 Coordinates](docs-cn/ports-01.md#node-2)

![计算检测框中心点](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[计算检测框中心点 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/090-sam2-bbox-center.json)

预览文本应包含 `"x": 24`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-segment-anything-2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Sam2VideoSegmentation`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-segment-anything-2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-segment-anything-2](https://github.com/kijai/ComfyUI-segment-anything-2) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `1` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
