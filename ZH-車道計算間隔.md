<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_ONNX" param="OnnxLaneIntervalMs" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車道計算間隔

**菜单:** 駕駛控制 \> 轉向 \> ONNX 車道與盲點

---

<!-- CARROT:SETTING:BEGIN OnnxLaneIntervalMs -->
<a id="OnnxLaneIntervalMs"></a>

## 車道計算間隔

`OnnxLaneIntervalMs`

從道路攝影機再次執行 ONNX 車道推理的最短間隔。

<!-- CARROT:AUTO:BEGIN OnnxLaneIntervalMs -->
<!-- CARROT:AUTO:SOURCE facts="1e8c7a4771583f411ec4cfb8a68c70df7e7378264f252373fdcb36ea0c311c6c" semantic="6bb0cf7448b51fc1df6286b3ba2eeb39e75a837ab1c03a6fbc48312a7bf174e3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `400ms`
- **范围:** `50ms` ~ `2000ms`
- **步长:** `50`
- **显示单位:** `ms`
- **菜单:** 駕駛控制 \> 轉向 \> ONNX 車道與盲點
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END OnnxLaneIntervalMs -->

<!-- CARROT:MANUAL:BEGIN OnnxLaneIntervalMs -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END OnnxLaneIntervalMs -->

<!-- CARROT:SETTING:END OnnxLaneIntervalMs -->
