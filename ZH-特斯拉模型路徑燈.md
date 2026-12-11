<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaModelPathSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉模型路徑燈

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaModelPathSignals -->
<a id="TeslaModelPathSignals"></a>

## 特斯拉模型路徑燈

`TeslaModelPathSignals`

獨立且預設關閉的路徑預測燈：需特斯拉自動轉向燈、資料共享、橫向控制啟用、30km/h 以上、相對車道曲率連續預測越線及新鮮 ONNX 虛線和相鄰車道證據。可能提前或錯誤亮燈；不恢復導航轉彎提前亮燈，不增加掉頭邏輯或轉向許可權。修改後重啟，需封閉場地驗證。

<!-- CARROT:AUTO:BEGIN TeslaModelPathSignals -->
<!-- CARROT:AUTO:SOURCE facts="b826cade6ffde813334ab56a09d13db2b0ece36a6bc309516fac4912b43f08a2" semantic="c4d6a209d0877d979b60e50da37363652938580a68fd6898912e97a6b7063349" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelPathSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelPathSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaModelPathSignals -->

<!-- CARROT:SETTING:END TeslaModelPathSignals -->
