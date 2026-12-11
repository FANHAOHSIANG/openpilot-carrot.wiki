<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_LIMIT" param="AutoRoadSpeedAdjust" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# AutoRoadLimitSpeedAdjust (50)%

**Menu:** Driving \> Speed & Decel \> Speed Limit

---

<!-- CARROT:SETTING:BEGIN AutoRoadSpeedAdjust -->
<a id="AutoRoadSpeedAdjust"></a>

## AutoRoadLimitSpeedAdjust (50)%

`AutoRoadSpeedAdjust`

Automatic road adjustment cannot raise set speed. -1: sync to a lower road target; 0: keep; 50: weighted decrease; 100: lower new limit.

<!-- CARROT:AUTO:BEGIN AutoRoadSpeedAdjust -->
<!-- CARROT:AUTO:SOURCE facts="6d1b57f45f7d33714fe35c38a9e4025e349b8608a10349896da2e9102a1116a8" semantic="886becaed8648457b3a3dea79b66c3b6cbd34a96b8310ac86b3e96fa583c6cf1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `-1%` ~ `100%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Speed Limit
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoRoadSpeedAdjust -->

<!-- CARROT:MANUAL:BEGIN AutoRoadSpeedAdjust -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoRoadSpeedAdjust -->

<!-- CARROT:SETTING:END AutoRoadSpeedAdjust -->
