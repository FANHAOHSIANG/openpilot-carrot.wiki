<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原車導航合流與分流駕駛輔助

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 原車導航合流與分流駕駛輔助

`VehicleNaviJunctionAssist`

外部導航未連線且原車導航確認的分流或合流點在300米以內時，車速超過36公里/小時則將最大加速度限制為0.8米/秒²。踩加速踏板解除，不增加換道或自動超車功能。

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="7036d992568a80a009b3b987977d1a66f082433522741d861dda2afaa92d46cd" semantic="481ee29cf92add5826f00b1e589572aa791f0e6b53921ef2714f2650386182f6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->
