<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手動變換車道轉向燈（試驗）

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手動變換車道轉向燈（試驗）

`ManualLaneChangeIndicator`

手動變道轉向燈不再以左側線色或中央線分類、右側道路邊緣間距限制點燈。仍要求車速至少5km/h、駕駛員意圖、實際邊界接近、有效車道寬度、連續性和近期目標線可信度，不請求自動轉向。兩秒內結束的接近請求後，獨立確認的同向手動轉彎可發出新請求；新的反向邊界接近在雙燈連續熄滅一秒後可重新確認。撥杆、反向燈、無效輸入和取消仍優先，保留轉向反饋隔離。接近中央線或駛向路外也可能點燈。 已有手動指示期間，若最近0.25秒內接近邊界至0.5米以內，可等待最多0.25秒確認短暫回退。Panda/SPAS確認雙側車道同向重新分配後，沿用首次發送起至少兩秒的保持，重新允許點燈的等待從確認跨線時計算。駕駛員反向轉向、撥杆操作和無效輸入仍立即取消。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="2b1303f845319cd8ef182d62d59b61f17ff0f63ef32f96db55f58060cd2f69e3" semantic="93469c6e3800b31b651f0a48218f3c76d5c292c694ebe84b467b0d8302e919a1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
