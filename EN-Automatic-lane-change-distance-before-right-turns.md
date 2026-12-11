<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic lane-change distance before right turns

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcRightLaneChange -->
<a id="VehicleNaviAtcRightLaneChange"></a>

## Automatic lane-change distance before right turns

`VehicleNaviAtcRightLaneChange`

Zero metres disables this feature. The selected distance applies on confirmed highways, capped at 500m otherwise. Existing ATC lane-change conditions apply.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="5731b73ec28f21fa2568e06629f8dfc5bb874651680aefc60cb89a7920020634" semantic="0ab63606295cc19db5d0a3dd7fa8c0dc49366e85c2ad0f77878f36b67a3b9440" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0m`
- **Range:** `0m` ~ `2000m`
- **Step:** `50`
- **Display unit:** `m`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcRightLaneChange -->
