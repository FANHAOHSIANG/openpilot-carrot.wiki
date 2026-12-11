<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="CruiseGapLevels" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap cycle levels

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN CruiseGapLevels -->
<a id="CruiseGapLevels"></a>

## Gap cycle levels

`CruiseGapLevels`

Number of levels cycled by the gap button, from 2 to the vehicle-supported maximum (the default). 2 uses TF1 and TF2; 3 uses TF1 through TF3. Applies on the next gap-button press and preserves unused TF and following responsiveness values. Applies with openpilot longitudinal control; stock ACC keeps its own levels.

<!-- CARROT:AUTO:BEGIN CruiseGapLevels -->
<!-- CARROT:AUTO:SOURCE facts="296965fb8f2bbc6b9fb9c8441f8a4a37c7104a1a3d51caa96db8336db4cea4d3" semantic="b0c0b1835200f829cf3b720e220a9de82a9a182ec659f15e08bda08023bb0830" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 4 levels (`4`)
- **Range:** 2 levels (`2`) ~ 4 levels (`4`)
- **Step:** `1`
- **Options:** `2` 2 levels, `3` 3 levels, `4` 4 levels
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseGapLevels -->

<!-- CARROT:MANUAL:BEGIN CruiseGapLevels -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CruiseGapLevels -->

<!-- CARROT:SETTING:END CruiseGapLevels -->
