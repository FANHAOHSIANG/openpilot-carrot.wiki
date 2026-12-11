<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_MAC" param="ClusterMacHudWarpOnAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 特效啟動加速度

**菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpOnAccel -->
<a id="ClusterMacHudWarpOnAccel"></a>

## Mac 特效啟動加速度

`ClusterMacHudWarpOnAccel`

正加速度持續達標才觸發。0.5–4.0 m/s²，預設 1.8；須比退出值高至少 0.1。數值越低越容易觸發，較緩加速也可能達標。只在來源選 Web 時使用。內部值×0.1 m/s²；不是車速或油門設定。

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpOnAccel -->
<!-- CARROT:AUTO:SOURCE facts="bcc319eab9c3f49697d9ad248a21f32ac571c7aa3ed04d12c09c06465093dcf2" semantic="a396a965cbf2912f9935f07d99d00e86235f3f632c11add724932c3ac4834296" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 1.8 m/s² (`18`)
- **范围:** 0.5 m/s² (`5`) ~ 4.0 m/s² (`40`)
- **步长:** `1`
- **选项:** `5` 0.5 m/s², `6` 0.6 m/s², `7` 0.7 m/s², `8` 0.8 m/s², `9` 0.9 m/s², `10` 1.0 m/s², `11` 1.1 m/s², `12` 1.2 m/s², `13` 1.3 m/s², `14` 1.4 m/s², `15` 1.5 m/s², `16` 1.6 m/s², `17` 1.7 m/s², `18` 1.8 m/s², `19` 1.9 m/s², `20` 2.0 m/s², `21` 2.1 m/s², `22` 2.2 m/s², `23` 2.3 m/s², `24` 2.4 m/s², `25` 2.5 m/s², `26` 2.6 m/s², `27` 2.7 m/s², `28` 2.8 m/s², `29` 2.9 m/s², `30` 3.0 m/s², `31` 3.1 m/s², `32` 3.2 m/s², `33` 3.3 m/s², `34` 3.4 m/s², `35` 3.5 m/s², `36` 3.6 m/s², `37` 3.7 m/s², `38` 3.8 m/s², `39` 3.9 m/s², `40` 4.0 m/s²
- **菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpOnAccel -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpOnAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpOnAccel -->

<!-- CARROT:SETTING:END ClusterMacHudWarpOnAccel -->
