<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviDecelCancel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Deceleration Cancel Request

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancel -->
<a id="VehicleNaviDecelCancel"></a>

## Stock Navigation Deceleration Cancel Request

`VehicleNaviDecelCancel`

Applies only when external navigation is disconnected (stock-navigation CAN). When enabled, while engaged (above about 18 km/h) and one of the kinds enabled below is decelerating, one press of cruise + or a gas tap (accelerator pressed for under 0.4 s) cancels that deceleration. The input does not raise the set speed (neither +1 nor the gas-tap +10). The cancel applies to that one camera or bump; the next one decelerates again. Signal and rear cameras and section enforcement cannot be cancelled; fixed cameras only when their own detail toggle is on. Turn each kind (box camera, mobile zone, speed bump, fixed camera) on or off in the details.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:AUTO:SOURCE facts="4ae5f34987db8cb1da71a7c029d9e6004b54927c1ac284a5ee6eb828bbcf5475" semantic="07357b57db0f3967cb39f5cdac4c019e08818f9461610aab1b6f5b859a086174" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancel -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancel -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancel -->
