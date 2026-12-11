<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviRampCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 出口匝道彎道預減速（條件觸發）

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRampCurveControl -->
<a id="VehicleNaviRampCurveControl"></a>

## 出口匝道彎道預減速（條件觸發）

`VehicleNaviRampCurveControl`

開啟原車導航彎道減速後，僅在確認附近出口及方向且只開啟對應轉向燈時允許出口匝道減速。方向不明、雙閃或無關分支路徑不使用。

<!-- CARROT:AUTO:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="433a74d9030c38e34e916413260845e7e35f0d32cd67b5499c377feb88b363c5" semantic="4ac049cf05c14904999c387c886902e1074725853fba4d7fa8fbb9989d33946b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 彎道·匝道·分流
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRampCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviRampCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviRampCurveControl -->
