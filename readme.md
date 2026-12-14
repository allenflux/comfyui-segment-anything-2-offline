<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Segment Anything 2 · 标记首帧主体，逐帧追踪视频遮罩"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/090-sam2-bbox-center.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 SAM 2 从单张图或视频里分离目标，支持自动分割、坐标提示和视频追踪。可以把 Florence2 的检测结果转换为坐标，也可以在跟踪偏离时补点修正遮罩。

## 使用示例

![载入视频与分割模型 → 在首帧标记主体 → 跟踪目标并补点修正 → 预览逐帧遮罩](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**6** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-segment-anything-2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **(Down)Load SAM2Model**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load SAM2Model](docs-cn/ports-01.md#node-1) | `DownloadAndLoadSAM2Model` | 4 / 0 | `SAM2MODEL` |
| [Florence2 Coordinates](docs-cn/ports-01.md#node-2) | `Florence2toCoordinates` | 3 / 0 | `STRING` · `BBOX` |
| [Sam2AutoSegmentation](docs-cn/ports-01.md#node-3) | `Sam2AutoSegmentation` | 16 / 0 | `MASK` · `IMAGE` · `BBOX` |
| [Sam2Segmentation](docs-cn/ports-01.md#node-4) | `Sam2Segmentation` | 3 / 5 | `MASK` |
| [Sam2VideoSegmentation](docs-cn/ports-01.md#node-5) | `Sam2VideoSegmentation` | 3 / 0 | `MASK` |
| [Sam2VideoSegmentationAddPoints](docs-cn/ports-01.md#node-6) | `Sam2VideoSegmentationAddPoints` | 4 / 3 | `SAM2MODEL` · `SAM2INFERENCESTATE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
