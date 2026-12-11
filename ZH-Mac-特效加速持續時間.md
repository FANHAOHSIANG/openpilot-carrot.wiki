<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_MAC" param="ClusterMacHudWarpDwellMs" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 特效加速持續時間

**菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpDwellMs -->
<a id="ClusterMacHudWarpDwellMs"></a>

## Mac 特效加速持續時間

`ClusterMacHudWarpDwellMs`

須連續達到啟動加速度的時間。300–2000 毫秒；350 毫秒＝0.35 秒。僅 Web 來源生效。短暫尖峰、過期／凍結資料不會累積觸發；不改變車輛控制。

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpDwellMs -->
<!-- CARROT:AUTO:SOURCE facts="9f2740ff48e858639965453bc1e4f4407f6bd2ea9213afbfaa15c6154a2f88d2" semantic="000b18a9edee86ff36b9f6961543f3641fa68296512942b10ba823e940723708" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `350ms`
- **范围:** `300ms` ~ `2000ms`
- **步长:** `50`
- **显示单位:** `ms`
- **菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpDwellMs -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpDwellMs -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpDwellMs -->

<!-- CARROT:SETTING:END ClusterMacHudWarpDwellMs -->
