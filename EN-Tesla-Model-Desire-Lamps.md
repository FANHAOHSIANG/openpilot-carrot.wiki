<!-- CARROT:GENERATED schema="1" locale="en" group="TESLA_FEATURES" param="TeslaModelDesireSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Model Desire Lamps

**Menu:** Driving \> Tesla \> Tesla Features

---

<!-- CARROT:SETTING:BEGIN TeslaModelDesireSignals -->
<a id="TeslaModelDesireSignals"></a>

## Tesla Model Desire Lamps

`TeslaModelDesireSignals`

Independent default-OFF lane-change prediction lamps: requires Tesla Automatic Turn Signals, Share Data, active lateral control, 30 km/h, repeated model lane-change probability and fresh ONNX dashed/adjacent-lane evidence. May light before an actual maneuver or falsely. Does not use navigation turn announcements, predict U-turns or authorize steering. Reboot and closed-course validation required.

<!-- CARROT:AUTO:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:AUTO:SOURCE facts="1ae1bb45ef806d23da5802eef9c7fe23ecf78f42272591f777f5c73353574b49" semantic="c28618af0d8b368578c424692d6898af7bb16da79f50ae585d00793d2bc1cbaf" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Tesla \> Tesla Features
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelDesireSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaModelDesireSignals -->

<!-- CARROT:SETTING:END TeslaModelDesireSignals -->
