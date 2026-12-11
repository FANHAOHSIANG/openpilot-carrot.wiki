<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelMobileZone" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 減速中止：移動測速區間

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelMobileZone -->
<a id="VehicleNaviDecelCancelMobileZone"></a>

## 減速中止：移動測速區間

`VehicleNaviDecelCancelMobileZone`

減速中止請求開啟時，允許用巡航 + 鍵或輕踩油門中止移動測速區間（導航藍色圓圈）的減速。導航減速模式（AutoNaviSpeedCtrlMode）為 3 時移動區間才會減速，模式 2 及以下不生效。

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelMobileZone -->
<!-- CARROT:AUTO:SOURCE facts="8d8b8cd3ed8344e21dd68906d88943a225ec0bf0b0c0d1021d76c2b9928dd717" semantic="448cc323d599b8b0cf385ac604c9b63fd7cc993826075fbe752dd3585e2171ae" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelMobileZone -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelMobileZone -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelMobileZone -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelMobileZone -->
