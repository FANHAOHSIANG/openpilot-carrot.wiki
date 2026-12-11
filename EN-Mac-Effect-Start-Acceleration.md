<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_MAC" param="ClusterMacHudWarpOnAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac Effect Start Acceleration

**Menu:** Display \> External HUD \> Mac External HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpOnAccel -->
<a id="ClusterMacHudWarpOnAccel"></a>

## Mac Effect Start Acceleration

`ClusterMacHudWarpOnAccel`

Positive acceleration must reach this value for the dwell period. 0.5–4.0 m/s²; default 1.8. Must exceed release by at least 0.1. Lower values may trigger during gentle acceleration. Used only with Web source. Stored in 0.1 m/s² units; not speed or throttle.

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpOnAccel -->
<!-- CARROT:AUTO:SOURCE facts="26e8ffc72d791f042ef7f1567e63714817565e842177af1f0700332989e637b9" semantic="a396a965cbf2912f9935f07d99d00e86235f3f632c11add724932c3ac4834296" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 1.8 m/s² (`18`)
- **Range:** 0.5 m/s² (`5`) ~ 4.0 m/s² (`40`)
- **Step:** `1`
- **Options:** `5` 0.5 m/s², `6` 0.6 m/s², `7` 0.7 m/s², `8` 0.8 m/s², `9` 0.9 m/s², `10` 1.0 m/s², `11` 1.1 m/s², `12` 1.2 m/s², `13` 1.3 m/s², `14` 1.4 m/s², `15` 1.5 m/s², `16` 1.6 m/s², `17` 1.7 m/s², `18` 1.8 m/s², `19` 1.9 m/s², `20` 2.0 m/s², `21` 2.1 m/s², `22` 2.2 m/s², `23` 2.3 m/s², `24` 2.4 m/s², `25` 2.5 m/s², `26` 2.6 m/s², `27` 2.7 m/s², `28` 2.8 m/s², `29` 2.9 m/s², `30` 3.0 m/s², `31` 3.1 m/s², `32` 3.2 m/s², `33` 3.3 m/s², `34` 3.4 m/s², `35` 3.5 m/s², `36` 3.6 m/s², `37` 3.7 m/s², `38` 3.8 m/s², `39` 3.9 m/s², `40` 4.0 m/s²
- **Menu:** Display \> External HUD \> Mac External HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpOnAccel -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpOnAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpOnAccel -->

<!-- CARROT:SETTING:END ClusterMacHudWarpOnAccel -->
