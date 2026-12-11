<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaModelDesireSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉模型意圖燈

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaModelDesireSignals -->
<a id="TeslaModelDesireSignals"></a>

## 特斯拉模型意圖燈

`TeslaModelDesireSignals`

獨立且預設關閉的變換車道預測燈：需特斯拉自動轉向燈、資料共享、橫向控制啟用、30km/h 以上、連續模型變換車道機率及新鮮 ONNX 虛線和相鄰車道證據。可能提前或錯誤亮燈，不使用導航轉彎預告，不實現掉頭，也不增加轉向許可權。修改後重啟，需封閉場地驗證。

<!-- CARROT:AUTO:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:AUTO:SOURCE facts="f99bf38a5886437e57329691519b260478dfd08adc7d69659b32409a6803df0b" semantic="c28618af0d8b368578c424692d6898af7bb16da79f50ae585d00793d2bc1cbaf" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelDesireSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaModelDesireSignals -->

<!-- CARROT:SETTING:END TeslaModelDesireSignals -->
