<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# NaviSpeedDecelRate 0.01m/s^2x(120)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## NaviSpeedDecelRate 0.01m/s^2x(120)

`AutoNaviSpeedDecelRate`

Used directly to calculate the approach curve for cameras and speed bumps. Neither stock nor external navigation adds a fixed two-second lead or scales this rate to 80%. The stored value is multiplied by 0.01 m/s², so 120 means 1.2 m/s². Lower values start slowing farther away; higher values start closer. Updating the software does not change an existing saved setting.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="00ba66fe661eab993eb8d50b7520552316d3d79a31d762737e8fac19366557c8" semantic="99aac010ec6902bcab0266c9563f644a3bc92450d4bc3b755aa616b79eda0a95" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `120`
- **Range:** `50` ~ `300`
- **Step:** `10`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedDecelRate -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedDecelRate -->

<!-- CARROT:SETTING:END AutoNaviSpeedDecelRate -->
