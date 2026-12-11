<!-- CARROT:GENERATED schema="1" locale="zh" group="SYS_CAMERA" param="UseWideCamera" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 使用廣角前置攝影機

**菜单:** 系統 \> 攝影機

---

<!-- CARROT:SETTING:BEGIN UseWideCamera -->
<a id="UseWideCamera"></a>

## 使用廣角前置攝影機

`UseWideCamera`

預設開啟。僅在廣角前置攝影機故障的裝置上關閉。關閉後，camerad 會將廣角攝影機排除在同步之外，modeld 會將普通前置攝影機畫面複用於兩個模型輸入。攝像範圍和模型效能可能會變化。更改後請重啟裝置。

<!-- CARROT:AUTO:BEGIN UseWideCamera -->
<!-- CARROT:AUTO:SOURCE facts="1466fae83021ccea2d2c899ece2eb077e6a7a21ae96d7fe2ff26beeb194dac51" semantic="07421f7123de8015a0e1a993720319fe18eaa0e77fb1d6a094b0530d7206891c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 系統 \> 攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseWideCamera -->

<!-- CARROT:MANUAL:BEGIN UseWideCamera -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseWideCamera -->

<!-- CARROT:SETTING:END UseWideCamera -->
