<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 減速時車距餘量 (0%)

**菜单:** 駕駛控制 \> 巡航與車距 \> 車距

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## 減速時車距餘量 (0%)

`TFollowDecelBoost`

根據減速強度在基礎目標車距上只增加一次餘量，持續減速時不會重複累加。數值越高餘量越大，減速減弱時逐漸釋放。0%關閉額外餘量，已施加的餘量會逐漸解除。減速時仍保留基礎車距縮短暫停功能。

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="74e64b4c05be0e8d51a281bc3cd7c712fef42c394768a7c2391270291b931821" semantic="2ffd0192b0884ef416c8c6e88d19af091b4a4e3dcc73bdb3d3f386597116699b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0%`
- **范围:** `0%` ~ `100%`
- **步长:** `10`
- **显示单位:** `%`
- **菜单:** 駕駛控制 \> 巡航與車距 \> 車距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
