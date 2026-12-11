<!-- CARROT:GENERATED schema="1" locale="zh" group="ATC_GENERAL" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: 自動轉向控制

**菜单:** ATC · 自動轉向 \> 通用 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: 自動轉向控制

`AutoTurnControl`

0: 關閉，1: 變換車道/轉彎，2: 變換車道/轉彎+速度，3: 速度。右轉前自動變換車道距離在詳細設定中調整，0米關閉，僅在模式1或2下工作。

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="1dfd4c19780a38b736edbba4291b3f28ec0147a58e4396abffe88241cc2dbfd4" semantic="876be990883abf87713ddfbd70015cb2cc1bf41e4576f9c785e22579440764eb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** ATC · 自動轉向 \> 通用 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
