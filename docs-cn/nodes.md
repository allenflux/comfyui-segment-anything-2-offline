# Segment Anything 2 · 节点索引

[返回项目首页](../readme.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### SAM2

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [(Down)Load SAM2Model](ports-01.md#node-1) | `DownloadAndLoadSAM2Model` | 4 / 0 | `SAM2MODEL` |
| [Florence2 Coordinates](ports-01.md#node-2) | `Florence2toCoordinates` | 3 / 0 | `STRING` · `BBOX` |
| [Sam2AutoSegmentation](ports-01.md#node-3) | `Sam2AutoSegmentation` | 16 / 0 | `MASK` · `IMAGE` · `BBOX` |
| [Sam2Segmentation](ports-01.md#node-4) | `Sam2Segmentation` | 3 / 5 | `MASK` |
| [Sam2VideoSegmentation](ports-01.md#node-5) | `Sam2VideoSegmentation` | 3 / 0 | `MASK` |
| [Sam2VideoSegmentationAddPoints](ports-01.md#node-6) | `Sam2VideoSegmentationAddPoints` | 4 / 3 | `SAM2MODEL` · `SAM2INFERENCESTATE` |
