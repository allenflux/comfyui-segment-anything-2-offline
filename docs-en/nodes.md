# Segment Anything 2 · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### SAM2

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [(Down)Load SAM2Model](ports-01.md#node-1) | `DownloadAndLoadSAM2Model` | 4 / 0 | `SAM2MODEL` |
| [Florence2 Coordinates](ports-01.md#node-2) | `Florence2toCoordinates` | 3 / 0 | `STRING` · `BBOX` |
| [Sam2AutoSegmentation](ports-01.md#node-3) | `Sam2AutoSegmentation` | 16 / 0 | `MASK` · `IMAGE` · `BBOX` |
| [Sam2Segmentation](ports-01.md#node-4) | `Sam2Segmentation` | 3 / 5 | `MASK` |
| [Sam2VideoSegmentation](ports-01.md#node-5) | `Sam2VideoSegmentation` | 3 / 0 | `MASK` |
| [Sam2VideoSegmentationAddPoints](ports-01.md#node-6) | `Sam2VideoSegmentationAddPoints` | 4 / 3 | `SAM2MODEL` · `SAM2INFERENCESTATE` |
