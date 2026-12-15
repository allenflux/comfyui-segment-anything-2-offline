# Segment Anything 2

[简体中文](readme.md) · English

## About

Track a subject through a video with SAM 2 and refine individual frames with point prompts. The same pack also segments still images.

**Features**

- Automatic masks and object bounding boxes
- Positive and negative point prompts per frame and object
- Point coordinates from Florence2 detections

<details>
<summary>Supported options for common parameters</summary>

- [(Down)Load SAM2Model](docs-en/ports-01.md#node-1) · `precision`  
  `fp16` · `bf16` · `fp32`

</details>

<a name="catalog"></a>

[Browse all 6 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Track a subject and refine video masks</summary>

1. Load the video and SAM 2.
2. Mark the subject in frame one.
3. Track and refine with extra points.
4. Preview the masks frame by frame.

Nodes · [(Down)Load SAM2Model](docs-en/ports-01.md#node-1) · [Sam2VideoSegmentationAddPoints](docs-en/ports-01.md#node-6) · [Sam2VideoSegmentation](docs-en/ports-01.md#node-5)

![Track a subject and refine video masks (Chinese diagram)](docs-cn/art/workflow.svg)

![(Down)Load SAM2Model wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Find the center of a bounding box</summary>

Calculate the center of bounding box `[8, 12, 40, 44]` at index `0`.

Example node · [Florence2 Coordinates](docs-en/ports-01.md#node-2)

![Find the center of a bounding box](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Find the center of a bounding box · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/090-sam2-bbox-center.json)

The preview should contain `"x": 24`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-segment-anything-2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Sam2VideoSegmentation`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](readme.md#original)
