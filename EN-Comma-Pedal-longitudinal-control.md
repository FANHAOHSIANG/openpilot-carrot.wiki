<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DEVICE" param="CommaPedalEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Comma Pedal longitudinal control

**Menu:** Vehicle & Hardware \> Device Hardware

---

<!-- CARROT:SETTING:BEGIN CommaPedalEnabled -->
<a id="CommaPedalEnabled"></a>

## Comma Pedal longitudinal control

`CommaPedalEnabled`

Allows longitudinal control through a Comma Pedal device in vehicles without ACC. Requires CC\_ONLY\_CAR and the vehicle's Cruise ready state to be off. When Cruise ready is on, OEM cruise control takes priority and Comma Pedal control is unavailable.

<!-- CARROT:AUTO:BEGIN CommaPedalEnabled -->
<!-- CARROT:AUTO:SOURCE facts="c3ae8cb912ac4439a58ebb4c954cc42a3675d90c6b93b2bb5520b88d1787f036" semantic="524816045365a3a8b20a9cb3d13ad582ac0951ec21a5286cc84007bec5cea707" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Device Hardware
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CommaPedalEnabled -->

<!-- CARROT:MANUAL:BEGIN CommaPedalEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CommaPedalEnabled -->

<!-- CARROT:SETTING:END CommaPedalEnabled -->
