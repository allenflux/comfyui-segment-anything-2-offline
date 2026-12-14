# ComfyUI-segment-anything-2 · 接线图册

[返回节点索引](../readme.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load SAM2Model](#node-1) | `DownloadAndLoadSAM2Model` | 4 / 0 | `SAM2MODEL` |
| [Florence2 Coordinates](#node-2) | `Florence2toCoordinates` | 3 / 0 | `STRING` · `BBOX` |
| [Sam2AutoSegmentation](#node-3) | `Sam2AutoSegmentation` | 16 / 0 | `MASK` · `IMAGE` · `BBOX` |
| [Sam2Segmentation](#node-4) | `Sam2Segmentation` | 3 / 5 | `MASK` |
| [Sam2VideoSegmentation](#node-5) | `Sam2VideoSegmentation` | 3 / 0 | `MASK` |
| [Sam2VideoSegmentationAddPoints](#node-6) | `Sam2VideoSegmentationAddPoints` | 4 / 3 | `SAM2MODEL` · `SAM2INFERENCESTATE` |

<a name="node-1"></a>

### (Down)Load SAM2Model

工作流标识 `DownloadAndLoadSAM2Model`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["(Down)Load SAM2Model"]
    A["device · COMBO<br/>model · COMBO<br/>precision · COMBO<br/>segmentor · COMBO"] -->|必填| N
    N -->|输出| Z["sam2_model · SAM2MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `device` | `COMBO` | `cuda` / `cpu` / `mps` |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| 必填 | `segmentor` | `COMBO` | 下拉选项 |
| 输出 1 | `sam2_model` | `SAM2MODEL` | — |

<a name="node-2"></a>

### Florence2 Coordinates

工作流标识 `Florence2toCoordinates`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["Florence2 Coordinates"]
    A["batch · BOOLEAN<br/>data · JSON<br/>index · STRING"] -->|必填| N
    N -->|输出| Z["center_coordinates · STRING<br/>bboxes · BBOX"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch` | `BOOLEAN` | 布尔值 |
| 必填 | `data` | `JSON` | — |
| 必填 | `index` | `STRING` | 文本 |
| 输出 1 | `center_coordinates` | `STRING` | 文本 |
| 输出 2 | `bboxes` | `BBOX` | — |

<a name="node-3"></a>

### Sam2AutoSegmentation

工作流标识 `Sam2AutoSegmentation`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["Sam2AutoSegmentation"]
    A["box_nms_thresh · FLOAT<br/>crop_n_layers · INT<br/>crop_n_points_downscale_factor · INT<br/>crop_nms_thresh · FLOAT<br/>另有 12 项"] -->|必填| N
    N -->|输出| Z["mask · MASK<br/>segmented_image · IMAGE<br/>bbox · BBOX"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `box_nms_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `crop_n_layers` | `INT` | 整数 |
| 必填 | `crop_n_points_downscale_factor` | `INT` | 整数 |
| 必填 | `crop_nms_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `crop_overlap_ratio` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `min_mask_region_area` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `points_per_batch` | `INT` | 整数 |
| 必填 | `points_per_side` | `INT` | 整数 |
| 必填 | `pred_iou_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sam2_model` | `SAM2MODEL` | — |
| 必填 | `stability_score_offset` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `stability_score_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `use_m2m` | `BOOLEAN` | 布尔值 |
| 输出 1 | `mask` | `MASK` | 遮罩 |
| 输出 2 | `segmented_image` | `IMAGE` | 图像批次 |
| 输出 3 | `bbox` | `BBOX` | — |

<a name="node-4"></a>

### Sam2Segmentation

工作流标识 `Sam2Segmentation`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["Sam2Segmentation"]
    A["image · IMAGE<br/>keep_model_loaded · BOOLEAN<br/>sam2_model · SAM2MODEL"] -->|必填| N
    B["bboxes · BBOX<br/>coordinates_negative · STRING<br/>coordinates_positive · STRING<br/>individual_objects · BOOLEAN<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `sam2_model` | `SAM2MODEL` | — |
| 可选 | `bboxes` | `BBOX` | — |
| 可选 | `coordinates_negative` | `STRING` | 接线输入 |
| 可选 | `coordinates_positive` | `STRING` | 接线输入 |
| 可选 | `individual_objects` | `BOOLEAN` | 布尔值 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Sam2VideoSegmentation

工作流标识 `Sam2VideoSegmentation`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["Sam2VideoSegmentation"]
    A["inference_state · SAM2INFERENCESTATE<br/>keep_model_loaded · BOOLEAN<br/>sam2_model · SAM2MODEL"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inference_state` | `SAM2INFERENCESTATE` | — |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `sam2_model` | `SAM2MODEL` | — |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-6"></a>

### Sam2VideoSegmentationAddPoints

工作流标识 `Sam2VideoSegmentationAddPoints`　·　菜单 `SAM2`

```mermaid
flowchart LR
    N["Sam2VideoSegmentationAddPoints"]
    A["coordinates_positive · STRING<br/>frame_index · INT<br/>object_index · INT<br/>sam2_model · SAM2MODEL"] -->|必填| N
    B["coordinates_negative · STRING<br/>image · IMAGE<br/>prev_inference_state · SAM2INFERENCESTATE"] -->|可选| N
    N -->|输出| Z["sam2_model · SAM2MODEL<br/>inference_state · SAM2INFERENCESTATE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `coordinates_positive` | `STRING` | 接线输入 |
| 必填 | `frame_index` | `INT` | 整数 |
| 必填 | `object_index` | `INT` | 整数 |
| 必填 | `sam2_model` | `SAM2MODEL` | — |
| 可选 | `coordinates_negative` | `STRING` | 接线输入 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `prev_inference_state` | `SAM2INFERENCESTATE` | — |
| 输出 1 | `sam2_model` | `SAM2MODEL` | — |
| 输出 2 | `inference_state` | `SAM2INFERENCESTATE` | — |

[返回节点索引](../readme.md#catalog)
