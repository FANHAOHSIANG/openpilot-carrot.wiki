<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="CenterToFrontRatio" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Center of gravity ratio

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN CenterToFrontRatio -->
<a id="CenterToFrontRatio"></a>

## Center of gravity ratio

`CenterToFrontRatio`

0=vehicle default. Otherwise 31–69%=wheelbase×ratio. Changes apply smoothly without restarting. Defaults: Hyundai/Kia/Genesis 40%, Toyota/Lexus 44%, Mazda 41%, Volkswagen 45%; Honda varies by model. Compare a small increase for late entry or a decrease for cutting inside. Effects depend on lane mode and vehicle. Keep SAD and SR unchanged. Revert to the previous value or 0 if worse.

<!-- CARROT:AUTO:BEGIN CenterToFrontRatio -->
<!-- CARROT:AUTO:SOURCE facts="4b4da3c8c4d419c9a43af773d8645e3e37d453533a206bf5b8ec03ef75ea84e9" semantic="d4b6f043e043c24d9374dd5006cf59e51010c7c93b6c8104806d2ad6279229a8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `69%`
- **Step:** `1`
- **Display unit:** `%`
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CenterToFrontRatio -->

<!-- CARROT:MANUAL:BEGIN CenterToFrontRatio -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CenterToFrontRatio -->

<!-- CARROT:SETTING:END CenterToFrontRatio -->
