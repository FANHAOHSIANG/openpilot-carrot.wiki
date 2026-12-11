<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navi Curve Speed Factor (100%)

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveSpeedFactor -->
<a id="VehicleNaviCurveSpeedFactor"></a>

## Stock Navi Curve Speed Factor (100%)

`VehicleNaviCurveSpeedFactor`

Dedicated stock-navigation scale factor applied to the same curvature-speed table (V\_CURVE\_LOOKUP) used by external navigation. Lower values slow down more in curves; higher values pass faster. The curve minimum-speed setting also applies.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="6cb7effe0df0d02e8fc8221b6d5811e1a9bca45172bcebe59b49d794d35855a9" semantic="d8691036c729e178e9a29b63f7922c5fbaa0d439cf0f68bfbe40d325d467a904" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `300%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:SETTING:END VehicleNaviCurveSpeedFactor -->
