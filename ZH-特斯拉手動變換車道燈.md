<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaManualLaneSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉手動變換車道燈

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaManualLaneSignals -->
<a id="TeslaManualLaneSignals"></a>

## 特斯拉手動變換車道燈

`TeslaManualLaneSignals`

需開啟特斯拉自動轉向燈和資料共享。30km/h 以上結合駕駛員轉向意圖、持續接近車道線、連續 ONNX 虛線分類與相鄰車道幾何，僅請求左右燈，巡航未啟用也可使用。實線、未知或過期結果禁止新自動請求，不限制真實撥杆。不能證明車道線顏色或同向車流，不增加轉向許可權。預設關閉，修改後重啟，需封閉場地實車驗證。

<!-- CARROT:AUTO:BEGIN TeslaManualLaneSignals -->
<!-- CARROT:AUTO:SOURCE facts="57860018f9e3223aa70e8b7836c3b457e227a0df384ab7a9acbfcedfc3d15094" semantic="6bbae9c90c70b83ab5252119267d7157b67dffb0b8df89c015fc0104de9f77da" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaManualLaneSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaManualLaneSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaManualLaneSignals -->

<!-- CARROT:SETTING:END TeslaManualLaneSignals -->
