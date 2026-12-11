<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_MAC" param="ClusterMacHudWarpOffAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 特效退出加速度

**菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpOffAccel -->
<a id="ClusterMacHudWarpOffAccel"></a>

## Mac 特效退出加速度

`ClusterMacHudWarpOffAccel`

加速度低於此值時開始淡出，預設 1.2 m/s²。至少 0.1，且須比啟動值低至少 0.1，避免臨界值閃爍。降低啟動值前可先降低退出值。警示、煞車與失效資料仍立即停用，不等待淡出。

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpOffAccel -->
<!-- CARROT:AUTO:SOURCE facts="9dc6ef1d974bc894c87200f0e3bcfe4eee3ac0e588516edf741b7291b6df0c30" semantic="159c1cbf768b9ec0ab9d93066b5c16a90b8b0b1fab70024aefe933b24c77650b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 1.2 m/s² (`12`)
- **范围:** 0.1 m/s² (`1`) ~ 3.9 m/s² (`39`)
- **步长:** `1`
- **选项:** `1` 0.1 m/s², `2` 0.2 m/s², `3` 0.3 m/s², `4` 0.4 m/s², `5` 0.5 m/s², `6` 0.6 m/s², `7` 0.7 m/s², `8` 0.8 m/s², `9` 0.9 m/s², `10` 1.0 m/s², `11` 1.1 m/s², `12` 1.2 m/s², `13` 1.3 m/s², `14` 1.4 m/s², `15` 1.5 m/s², `16` 1.6 m/s², `17` 1.7 m/s², `18` 1.8 m/s², `19` 1.9 m/s², `20` 2.0 m/s², `21` 2.1 m/s², `22` 2.2 m/s², `23` 2.3 m/s², `24` 2.4 m/s², `25` 2.5 m/s², `26` 2.6 m/s², `27` 2.7 m/s², `28` 2.8 m/s², `29` 2.9 m/s², `30` 3.0 m/s², `31` 3.1 m/s², `32` 3.2 m/s², `33` 3.3 m/s², `34` 3.4 m/s², `35` 3.5 m/s², `36` 3.6 m/s², `37` 3.7 m/s², `38` 3.8 m/s², `39` 3.9 m/s²
- **菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpOffAccel -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpOffAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpOffAccel -->

<!-- CARROT:SETTING:END ClusterMacHudWarpOffAccel -->
