<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_MAC" param="ClusterMacHudEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 啟用 Mac 外接 HUD

**菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudEnabled -->
<a id="ClusterMacHudEnabled"></a>

## 啟用 Mac 外接 HUD

`ClusterMacHudEnabled`

僅啟停 Mac 外接顯示器，不關閉 JetLink App、AI 推理或 C4 直連 HUD。仍遵守原本點火與除錯顯示條件。請停車後調整；需要支援此設定的新版 Mac helper。

<!-- CARROT:AUTO:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:AUTO:SOURCE facts="5a695fe74c05c1ff48f9bb81df7a892b5efd69fb93248aff5921199cefa7a1da" semantic="693a5ff0ace0de16d7c08bfaf57f7435626af7c263dbc7b512befc3b60cc1e05" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 啟用 (`1`)
- **范围:** 關閉 (`0`) ~ 啟用 (`1`)
- **步长:** `1`
- **选项:** `0` 關閉, `1` 啟用
- **菜单:** 顯示 \> 外接 HUD \> Mac 外接 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudEnabled -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudEnabled -->

<!-- CARROT:SETTING:END ClusterMacHudEnabled -->
