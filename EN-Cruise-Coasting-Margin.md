<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CruiseCoastingPercent" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Coasting Margin

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CruiseCoastingPercent -->
<a id="CruiseCoastingPercent"></a>

## Cruise Coasting Margin

`CruiseCoastingPercent`

0% keeps existing control. Relaxes cruise braking above the set speed and restores it near the margin ceiling, without raising the set speed or disabling SCC. Applies only to ordinary cruise without leads, stopping, or external speed control.

<!-- CARROT:AUTO:BEGIN CruiseCoastingPercent -->
<!-- CARROT:AUTO:SOURCE facts="696f6502f240d150ac72b1c529778b42b2651949d4eee98bc86757edc5a5aa4b" semantic="152e1b045b50cfe21b33ba347caf9fa5a6bd828c5cb7ab512c23c07a5751b347" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `10%`
- **Step:** `1`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Carrot Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseCoastingPercent -->

<!-- CARROT:MANUAL:BEGIN CruiseCoastingPercent -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CruiseCoastingPercent -->

<!-- CARROT:SETTING:END CruiseCoastingPercent -->
