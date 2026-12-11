<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="VEgoStopping" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# VEgoStopping(50)x0.01

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN VEgoStopping -->
<a id="VEgoStopping"></a>

## VEgoStopping(50)x0.01

`VEgoStopping`

Uses planned speeds to determine stop entry and departure. Lower values delay stop recognition and may release stop state sooner on departure. The minimum is 10 (0.10 m/s); previously stored values below 10 are automatically raised to 10.

<!-- CARROT:AUTO:BEGIN VEgoStopping -->
<!-- CARROT:AUTO:SOURCE facts="213584686175bbc38c1d3d8777a48ad3eca4715266c881feb16f6da0fd179243" semantic="c59ce0d6a6e4ee43cc1898fe156bd4342c147bbd042efd3b4ad4e6735f3b8d39" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `50`
- **Range:** `10` ~ `100`
- **Step:** `5`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VEgoStopping -->

<!-- CARROT:MANUAL:BEGIN VEgoStopping -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VEgoStopping -->

<!-- CARROT:SETTING:END VEgoStopping -->
