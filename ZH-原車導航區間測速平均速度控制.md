<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviSectionAvgControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原車導航區間測速平均速度控制

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSectionAvgControl -->
<a id="VehicleNaviSectionAvgControl"></a>

## 原車導航區間測速平均速度控制

`VehicleNaviSectionAvgControl`

僅在外部導航未連接時生效。區間限速乘以安全係數作為目標平均速度。低於目標速度行駛積累的時間可自動用於提高車速，最高不超過巡航設定速度。餘量用盡後恢復區間上限，離開區間時重置計算。巡航按鍵和油門保持原有操作。起點、中間及終點攝像頭仍應用點位減速。

<!-- CARROT:AUTO:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:AUTO:SOURCE facts="380d6421c18ab174fbb0e279dce6827b69dacf64faacf22267007e7cafccbbb0" semantic="013e808d6549273efe87c69872bd508c83d8e4e7a392db029d34db45cd507d72" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSectionAvgControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviSectionAvgControl -->

<!-- CARROT:SETTING:END VehicleNaviSectionAvgControl -->
