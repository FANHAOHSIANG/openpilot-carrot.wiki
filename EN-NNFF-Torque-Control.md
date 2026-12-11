<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_TORQUE_COEFF" param="NNFF" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# NNFF Torque Control

**Menu:** Driving \> Steering \> Advanced Torque \> Torque Coefficients

---

<!-- CARROT:SETTING:BEGIN NNFF -->
<a id="NNFF"></a>

## NNFF Torque Control

`NNFF`

Neural-network feedforward for torque steering. Enabling selects torque-controller tuning on vehicles without angle control and uses NNFF when a matching model is available. Vehicles supported by comma's own NNFF retain that path's precedence. Disabling turns off this NNFF option without changing NNFFLite. Defaults to off and appears only in Carrot Web search. Changes apply at the next onroad start or after a device reboot. Does not apply to angle-control vehicles.

<!-- CARROT:AUTO:BEGIN NNFF -->
<!-- CARROT:AUTO:SOURCE facts="8bff9e0a8b33e92ee2462a8f3877bf72d89dcb785a4f71014a892c08ce8a1695" semantic="7b796ecc417fa5f20863fc2b03023ff24d94c0ec9255a1d75fa3da69151cb068" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Advanced Torque \> Torque Coefficients
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END NNFF -->

<!-- CARROT:MANUAL:BEGIN NNFF -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END NNFF -->

<!-- CARROT:SETTING:END NNFF -->
