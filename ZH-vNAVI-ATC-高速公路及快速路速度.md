<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcHighwaySpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC 高速公路及快速路速度

**菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcHighwaySpeed -->
<a id="VehicleNaviAtcHighwaySpeed"></a>

## vNAVI ATC 高速公路及快速路速度

`VehicleNaviAtcHighwaySpeed`

在確認的高速公路和快速路上設置 ATC 轉彎與分岔目標速度。設為 0 時沿用原有速度邏輯。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:AUTO:SOURCE facts="31c5b2cec0d65eb2ad7348ad99d780dc43bcca9fe28375685bf24101d16baf75" semantic="1e519c58e490f516bad2b14f670c83890173bb0e81deac26f29c5c26e66b433b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h`
- **范围:** `0km/h` ~ `120km/h`
- **步长:** `5`
- **显示单位:** `km/h`
- **菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcHighwaySpeed -->
