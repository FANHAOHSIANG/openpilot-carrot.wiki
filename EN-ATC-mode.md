<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC mode

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMode -->
<a id="VehicleNaviAtcMode"></a>

## ATC mode

`VehicleNaviAtcMode`

0: off, 1: lane change/turn, 2: lane change/turn + speed, 3: speed. Set the right lane-change distance in details. Zero metres disables it. The add-on operates with mode 1 or 2.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:AUTO:SOURCE facts="413bef38aaf560321218dbf9a056661b55ca9ab89d1ab050a2d41e3b8f1641b0" semantic="687433501699908f248a517282290e236914494d261b13c6f7f81fd429164472" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMode -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMode -->

<!-- CARROT:SETTING:END VehicleNaviAtcMode -->
