<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelBump" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Deceleration Cancel: Speed Bump

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelBump -->
<a id="VehicleNaviDecelCancelBump"></a>

## Deceleration Cancel: Speed Bump

`VehicleNaviDecelCancelBump`

With the deceleration cancel request on, lets cruise + or a gas tap cancel a stock-navigation speed-bump deceleration. The input is used only while the bump target (from AutoNaviSpeedBumpSpeed, AutoNaviSpeedBumpTime and AutoNaviSpeedDecelRate) is below the set speed, i.e. actually decelerating. The cancel applies to the nearest bump only.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelBump -->
<!-- CARROT:AUTO:SOURCE facts="6494aba05231c00b0fae58e15d1b97bf1d62b6fa9dfc6dd36ac63329f39ae069" semantic="2a7b4e7d063b6859e6cb32e3c24836b537059edf6a9fdca651c90986e86fa83b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelBump -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelBump -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelBump -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelBump -->
