# Segment Anything 2 · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [(Down)Load SAM2Model](#node-1) | `DownloadAndLoadSAM2Model` | 4 / 0 | `SAM2MODEL` |
| [Florence2 Coordinates](#node-2) | `Florence2toCoordinates` | 3 / 0 | `STRING` · `BBOX` |
| [Sam2AutoSegmentation](#node-3) | `Sam2AutoSegmentation` | 16 / 0 | `MASK` · `IMAGE` · `BBOX` |
| [Sam2Segmentation](#node-4) | `Sam2Segmentation` | 3 / 5 | `MASK` |
| [Sam2VideoSegmentation](#node-5) | `Sam2VideoSegmentation` | 3 / 0 | `MASK` |
| [Sam2VideoSegmentationAddPoints](#node-6) | `Sam2VideoSegmentationAddPoints` | 4 / 3 | `SAM2MODEL` · `SAM2INFERENCESTATE` |

<a name="node-1"></a>

### (Down)Load SAM2Model

Workflow ID `DownloadAndLoadSAM2Model` · Menu `SAM2`

![(Down)Load SAM2Model · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `device` | `COMBO` | `cuda` / `cpu` / `mps` |
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| Required | `segmentor` | `COMBO` | Dropdown |
| Output 1 | `sam2_model` | `SAM2MODEL` | — |

<a name="node-2"></a>

### Florence2 Coordinates

Workflow ID `Florence2toCoordinates` · Menu `SAM2`

![Florence2 Coordinates · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch` | `BOOLEAN` | Boolean |
| Required | `data` | `JSON` | — |
| Required | `index` | `STRING` | Text |
| Output 1 | `center_coordinates` | `STRING` | Text |
| Output 2 | `bboxes` | `BBOX` | — |

<a name="node-3"></a>

### Sam2AutoSegmentation

Workflow ID `Sam2AutoSegmentation` · Menu `SAM2`

![Sam2AutoSegmentation · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `box_nms_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `crop_n_layers` | `INT` | Integer |
| Required | `crop_n_points_downscale_factor` | `INT` | Integer |
| Required | `crop_nms_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `crop_overlap_ratio` | `FLOAT` | 0.0 to 1.0 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `mask_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `min_mask_region_area` | `FLOAT` | 0.0 to 1.0 |
| Required | `points_per_batch` | `INT` | Integer |
| Required | `points_per_side` | `INT` | Integer |
| Required | `pred_iou_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `sam2_model` | `SAM2MODEL` | — |
| Required | `stability_score_offset` | `FLOAT` | 0.0 to 1.0 |
| Required | `stability_score_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `use_m2m` | `BOOLEAN` | Boolean |
| Output 1 | `mask` | `MASK` | Mask |
| Output 2 | `segmented_image` | `IMAGE` | Image batch |
| Output 3 | `bbox` | `BBOX` | — |

<a name="node-4"></a>

### Sam2Segmentation

Workflow ID `Sam2Segmentation` · Menu `SAM2`

![Sam2Segmentation · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `sam2_model` | `SAM2MODEL` | — |
| Optional | `bboxes` | `BBOX` | — |
| Optional | `coordinates_negative` | `STRING` | Connected input |
| Optional | `coordinates_positive` | `STRING` | Connected input |
| Optional | `individual_objects` | `BOOLEAN` | Boolean |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-5"></a>

### Sam2VideoSegmentation

Workflow ID `Sam2VideoSegmentation` · Menu `SAM2`

![Sam2VideoSegmentation · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inference_state` | `SAM2INFERENCESTATE` | — |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `sam2_model` | `SAM2MODEL` | — |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-6"></a>

### Sam2VideoSegmentationAddPoints

Workflow ID `Sam2VideoSegmentationAddPoints` · Menu `SAM2`

![Sam2VideoSegmentationAddPoints · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `coordinates_positive` | `STRING` | Connected input |
| Required | `frame_index` | `INT` | Integer |
| Required | `object_index` | `INT` | Integer |
| Required | `sam2_model` | `SAM2MODEL` | — |
| Optional | `coordinates_negative` | `STRING` | Connected input |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `prev_inference_state` | `SAM2INFERENCESTATE` | — |
| Output 1 | `sam2_model` | `SAM2MODEL` | — |
| Output 2 | `inference_state` | `SAM2INFERENCESTATE` | — |

[Node index](nodes.md)
