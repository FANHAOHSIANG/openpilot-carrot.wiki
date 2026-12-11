<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_MAC" param="ClusterMacHudEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Enable Mac HUD

**Menu:** Display \> External HUD \> Mac External HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudEnabled -->
<a id="ClusterMacHudEnabled"></a>

## Enable Mac HUD

`ClusterMacHudEnabled`

Controls only the Mac external display, not JetLink, inference or C4 direct HUD. Existing ignition/debug conditions remain. Change while parked; requires an updated Mac helper.

<!-- CARROT:AUTO:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:AUTO:SOURCE facts="279df4064ebb36fd3e6c1f26aca9ee39da343b2904debeb9aa2578a3b2105eff" semantic="693a5ff0ace0de16d7c08bfaf57f7435626af7c263dbc7b512befc3b60cc1e05" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** On (`1`)
- **Range:** Off (`0`) ~ On (`1`)
- **Step:** `1`
- **Options:** `0` Off, `1` On
- **Menu:** Display \> External HUD \> Mac External HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudEnabled -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudEnabled -->

<!-- CARROT:SETTING:END ClusterMacHudEnabled -->
