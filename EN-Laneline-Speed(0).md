<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANEMODE" param="UseLaneLineSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Laneline: Speed(0)

**Menu:** Driving \> Steering \> Lane Mode

---

<!-- CARROT:SETTING:BEGIN UseLaneLineSpeed -->
<a id="UseLaneLineSpeed"></a>

## Laneline: Speed(0)

`UseLaneLineSpeed`

Uses lane mode above the set speed. Temporarily switches to laneless if model speed starts below 70% of measured speed or ends below 70% of its starting value; recovery requires about one second of acceptable conditions.

<!-- CARROT:AUTO:BEGIN UseLaneLineSpeed -->
<!-- CARROT:AUTO:SOURCE facts="f29f35d1cfa0b9bcc3d75a97ea948bb89d00f518fd9d706a4c4eecbfa579c3b8" semantic="687a47fd92ce1f5a23ce8f8c94baa58f326faec3824be0b45eac58c1116c2551" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0km/h / mph (IsMetric)`
- **Range:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **Step:** `1`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Steering \> Lane Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseLaneLineSpeed -->

<!-- CARROT:MANUAL:BEGIN UseLaneLineSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseLaneLineSpeed -->

<!-- CARROT:SETTING:END UseLaneLineSpeed -->
