<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelUnknown" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Deceleration Cancel: Undetected Camera Kind \[Experimental\]

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelUnknown -->
<a id="VehicleNaviDecelCancelUnknown"></a>

## Deceleration Cancel: Undetected Camera Kind \[Experimental\]

`VehicleNaviDecelCancelUnknown`

With the deceleration cancel request on, lets cruise + or a gas tap cancel the deceleration for a stock-navigation enforcement warning whose camera kind preview was not received or not understood (experimental). Because the kind is unknown it can include signal or speed cameras that send no preview, so this is off by default and must be turned on separately even with the master on. Not applied to warnings at 30 km/h or below (school and senior zones) or inside a section. If a signal, rear or fixed preview is matched after the cancel, that kind's rule applies.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:AUTO:SOURCE facts="8bc8893d23a43841d1f2fb0d19df30076311c0e749afae9562770db836cdfeb7" semantic="a90afe4abc086c1b067ebd5842a9d4b62018b57a4775268e06bd5c62831e28de" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelUnknown -->
