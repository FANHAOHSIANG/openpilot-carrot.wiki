<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Speed Bump Early Release Distance (200 cm)

**Menu:** Driving \> Speed & Decel \> Speed Bump

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## Speed Bump Early Release Distance (200 cm)

`AutoNaviSpeedBumpEndDistance`

While external navigation is connected, release uses only its remaining distance; otherwise it uses stock-navigation distance. Release the speed-bump deceleration limit when the remaining distance from stock navigation or Carrot Navi is at or below this value. Stored in cm and displayed in ft in imperial mode; 0 keeps control until the received point. This compensates when the mapped bump lies behind the physical bump and speed recovery otherwise starts late. Setting it too high can allow acceleration before the actual bump.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="8749eb09f6d99434bdc26001c90dfcb1b4b89f84bdfebadaa58f89ff08da277e" semantic="bf6b44480cb3ed991ed6d99a3cc017c45f7f533df37734dd7bccfd0784be7ee2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `200cm`
- **Range:** `0cm` ~ `5000cm`
- **Step:** `10`
- **Display unit:** `cm`
- **Menu:** Driving \> Speed & Decel \> Speed Bump
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->
