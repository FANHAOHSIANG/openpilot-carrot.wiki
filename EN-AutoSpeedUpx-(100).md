<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_LIMIT" param="AutoSpeedUptoRoadSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# AutoSpeedUpx:(100)%

**Menu:** Driving \> Speed & Decel \> Speed Limit

---

<!-- CARROT:SETTING:BEGIN AutoSpeedUptoRoadSpeedLimit -->
<a id="AutoSpeedUptoRoadSpeedLimit"></a>

## AutoSpeedUpx:(100)%

`AutoSpeedUptoRoadSpeedLimit`

This test branch caps automatic increases at the selected cruise speed. Only an explicit SPEED UP command can use the increase ratio. Zero also disables automatic road adjustment.

<!-- CARROT:AUTO:BEGIN AutoSpeedUptoRoadSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="0b15ab9320043167362ad119d18b5a8cb5a277ab6c5f0b24917942b712074a4a" semantic="635efa886f5fb62820d6727991b79b1e8fe7c4d44c0354f0cb1e23692206444a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `200%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Speed Limit
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoSpeedUptoRoadSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN AutoSpeedUptoRoadSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoSpeedUptoRoadSpeedLimit -->

<!-- CARROT:SETTING:END AutoSpeedUptoRoadSpeedLimit -->
