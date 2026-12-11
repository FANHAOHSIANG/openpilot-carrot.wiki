<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviSpeedCtrlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 導航減速模式 (2)

**菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedCtrlMode -->
<a id="AutoNaviSpeedCtrlMode"></a>

## 導航減速模式 (2)

`AutoNaviSpeedCtrlMode`

0: 不使用, 1: 速限攝影機, 2: 攝影機 + 減速帶, 3: 攝影機 + 減速帶 + APN 速限攝影機 原車導航 CAN（VehicleNaviCanControl）的移動測速區間（導航藍色圓圈）也遵循此值：3 時減速，2 及以下忽略移動區間警告。同一警告中若同時存在固定、闖紅燈或後向攝影機，則始終減速。

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedCtrlMode -->
<!-- CARROT:AUTO:SOURCE facts="c92912a3b8fc0374aa293c2809431b31ab630e52d1d257b20af83864f3e18bdd" semantic="44b8c8548aa504aacebc7254312cdffcfb364e955ea7ac58da7ac06b025fef0a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `2`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedCtrlMode -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedCtrlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedCtrlMode -->

<!-- CARROT:SETTING:END AutoNaviSpeedCtrlMode -->
