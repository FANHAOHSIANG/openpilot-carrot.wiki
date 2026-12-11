<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="AutoCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CurveSpeedFactor(100%)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN AutoCurveSpeedFactor -->
<a id="AutoCurveSpeedFactor"></a>

## CurveSpeedFactor(100%)

`AutoCurveSpeedFactor`

Higher values lower the lateral-acceleration budget and curve target speed. Slowing starts according to the distance to the curve.

<!-- CARROT:AUTO:BEGIN AutoCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="b2ec8665492d0491381cd4f31f8d03f5d9ebe28fd705cc3296e5aba1d62d62ec" semantic="165710ed65cbd348a6aa2fa60574101c10f43c0857af1228e559ec64650f4c27" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `300%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN AutoCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoCurveSpeedFactor -->

<!-- CARROT:SETTING:END AutoCurveSpeedFactor -->
