<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="CruiseGapLevels" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車距迴圈級數

**菜单:** 駕駛控制 \> 巡航與車距 \> 車距

---

<!-- CARROT:SETTING:BEGIN CruiseGapLevels -->
<a id="CruiseGapLevels"></a>

## 車距迴圈級數

`CruiseGapLevels`

車距按鈕迴圈的級數，可選2級至車輛支援的最大級數，預設使用車輛最大級數。2使用TF1和TF2，3使用TF1至TF3。下次按車距按鈕時生效，保留未使用的TF和跟車響應性設定。僅在openpilot控制加減速時應用，不改變原廠ACC的級數。

<!-- CARROT:AUTO:BEGIN CruiseGapLevels -->
<!-- CARROT:AUTO:SOURCE facts="42efd47b3e8a83eebd4c4019e8b67f76dcd812f7c33bf99a1ec99dc687aa090f" semantic="b0c0b1835200f829cf3b720e220a9de82a9a182ec659f15e08bda08023bb0830" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 4級 (`4`)
- **范围:** 2級 (`2`) ~ 4級 (`4`)
- **步长:** `1`
- **选项:** `2` 2級, `3` 3級, `4` 4級
- **菜单:** 駕駛控制 \> 巡航與車距 \> 車距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseGapLevels -->

<!-- CARROT:MANUAL:BEGIN CruiseGapLevels -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CruiseGapLevels -->

<!-- CARROT:SETTING:END CruiseGapLevels -->
