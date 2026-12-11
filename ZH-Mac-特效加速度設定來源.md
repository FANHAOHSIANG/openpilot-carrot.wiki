<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_MAC" param="ClusterMacHudWarpThresholdSource" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 特效加速度設定來源

**菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpThresholdSource -->
<a id="ClusterMacHudWarpThresholdSource"></a>

## Mac 特效加速度設定來源

`ClusterMacHudWarpThresholdSource`

0 沿用 Mac 本機的三項門檻；1 使用下方 Web 設定。啟用 Web 來源不會自動打開流光。兩款背景效果共用門檻；只改顯示，不改車輛加速。請停車後調整；收到有效完整快照後套用。

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:AUTO:SOURCE facts="12b84db4e601fdc6d6aa7ee46577a85e8b36334897c6ad0c8d409174d034dec7" semantic="09f845640193931b98a86450e35f6fa03128a12a39f4b4ec8e4ffa749e3df869" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 沿用 Mac 本機 (`0`)
- **范围:** 沿用 Mac 本機 (`0`) ~ 使用 Carrot Web 設定 (`1`)
- **步长:** `1`
- **选项:** `0` 沿用 Mac 本機, `1` 使用 Carrot Web 設定
- **菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:SETTING:END ClusterMacHudWarpThresholdSource -->
