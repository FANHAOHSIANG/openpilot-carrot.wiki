<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 駕駛模式: 初始 (3)

**菜单:** 駕駛控制 \> 巡航與車距 \> 加速特性 \> 駕駛模式

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 駕駛模式: 初始 (3)

`MyDrivingMode`

1: 節能 - 最大加速度×0.9，時間車距×1.1，前車反應最高2。 2: 安全 - 最大加速度×0.8，時間車距×1.2，前車反應最高3，並保留提前平緩減速的餘量。 3: 標準 - 基本加速度及車距，使用選定的反應。 4: 動態 - 最大加速度×1.2，保留選定的反應；停用紅綠燈停車。 不另行疊加模式專屬的加加速度調整。模式車距餘量逐漸釋放。較低的反應值及0均不會提高。

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="3db25ac929888565ed87630fae354e88de633c8e909b323ea93043e2cb78a27b" semantic="bef42a95d451c45796dc99d84972877f94aa98c2e2ea19b76f251dc88a41b263" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `3`
- **范围:** `1` ~ `4`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 巡航與車距 \> 加速特性 \> 駕駛模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->
