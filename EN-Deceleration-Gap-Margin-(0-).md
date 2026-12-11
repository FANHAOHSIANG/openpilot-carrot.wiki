<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Deceleration Gap Margin (0%)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## Deceleration Gap Margin (0%)

`TFollowDecelBoost`

Adds a single deceleration-dependent margin to the baseline target gap without accumulating it during sustained braking. Higher values add more space. Extra margin releases progressively as braking eases. 0% disables added margin; any already-applied margin releases gradually. Baseline gap-reduction hold during deceleration remains active.

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="7982cd924fa534e32c9522c97b0c40f7c85df94fdff015fb66ea51c92f82b1ba" semantic="2ffd0192b0884ef416c8c6e88d19af091b4a4e3dcc73bdb3d3f386597116699b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `100%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
