<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 允許在預測路徑(MPP)上彎道減速

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## 允許在預測路徑(MPP)上彎道減速

`VehicleNaviCurveMppControl`

開啟原車導航彎道減速後，也允許對未設目的地的預測路徑減速。關閉則僅用於目的地引導路徑，仍需滿足高速公路、匝道和路徑有效條件。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="38b626148c86db75cb624fb23c66a59bd66e5fd3e1b05083875949ab2f885815" semantic="9c24234ed431ae7ea97053ff9dc3da1455ba7fcf41c8346d4bb36c134d2abaf3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->
