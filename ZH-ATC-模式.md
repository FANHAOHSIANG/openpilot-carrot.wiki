<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 模式

**菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMode -->
<a id="VehicleNaviAtcMode"></a>

## ATC 模式

`VehicleNaviAtcMode`

0: 關閉，1: 變道/轉彎，2: 變道/轉彎+速度，3: 速度。右轉前自動變道距離在詳細設置中調整，0米關閉，僅在模式1或2下工作。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:AUTO:SOURCE facts="982f3e8b1d5f1687151940ae0b05aa08a108473343d83bbbf25dea2ddf25987c" semantic="687433501699908f248a517282290e236914494d261b13c6f7f81fd429164472" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMode -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMode -->

<!-- CARROT:SETTING:END VehicleNaviAtcMode -->
