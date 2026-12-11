<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_MAC" param="ClusterMacHudWarpDwellMs" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac Effect Acceleration Dwell

**Menu:** Display \> External HUD \> Mac External HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpDwellMs -->
<a id="ClusterMacHudWarpDwellMs"></a>

## Mac Effect Acceleration Dwell

`ClusterMacHudWarpDwellMs`

Required continuous time above start acceleration. 300–2000 ms; 350 ms = 0.35 s. Web source only. Spikes, stale or frozen telemetry do not accumulate a trigger. Display only.

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpDwellMs -->
<!-- CARROT:AUTO:SOURCE facts="bf12d37afd82e2067b337e52a7012686676f39671050ec986f3a89dfea529779" semantic="000b18a9edee86ff36b9f6961543f3641fa68296512942b10ba823e940723708" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `350ms`
- **Range:** `300ms` ~ `2000ms`
- **Step:** `50`
- **Display unit:** `ms`
- **Menu:** Display \> External HUD \> Mac External HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpDwellMs -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpDwellMs -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpDwellMs -->

<!-- CARROT:SETTING:END ClusterMacHudWarpDwellMs -->
