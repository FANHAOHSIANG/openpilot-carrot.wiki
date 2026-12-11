<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_MAC" param="ClusterMacHudWarpThresholdSource" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac Effect Threshold Source

**Menu:** Display \> External HUD \> Mac External HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpThresholdSource -->
<a id="ClusterMacHudWarpThresholdSource"></a>

## Mac Effect Threshold Source

`ClusterMacHudWarpThresholdSource`

0 retains all three local Mac thresholds; 1 uses the Web values below. Does not enable effects by itself. Both background styles share thresholds; display only, no acceleration control. Change while parked; applies on a valid complete snapshot.

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:AUTO:SOURCE facts="d346a9de0070ca34caadb6f7a646e1e9f795b8aead1e16ecc2061c7e85c625b7" semantic="09f845640193931b98a86450e35f6fa03128a12a39f4b4ec8e4ffa749e3df869" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Mac local thresholds (`0`)
- **Range:** Mac local thresholds (`0`) ~ Use Carrot Web thresholds (`1`)
- **Step:** `1`
- **Options:** `0` Mac local thresholds, `1` Use Carrot Web thresholds
- **Menu:** Display \> External HUD \> Mac External HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:SETTING:END ClusterMacHudWarpThresholdSource -->
