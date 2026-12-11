<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_AUTOCRUISE" param="AutoGasCancelSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自動巡航: 鬆開油門取消速度

**菜单:** 駕駛控制 \> 啟動·自動 \> 自動巡航

---

<!-- CARROT:SETTING:BEGIN AutoGasCancelSpeed -->
<a id="AutoGasCancelSpeed"></a>

## 自動巡航: 鬆開油門取消速度

`AutoGasCancelSpeed`

鬆開油門踏板時，當前速度低於設定值則取消巡航。

<!-- CARROT:AUTO:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:AUTO:SOURCE facts="a0b640c5e509b387620bbb5b4334467babb87fbf878e2861cf069948229f7f04" semantic="9259483f71195eb152ab1db97c30e5a8969f3d0ed4b05db89a6c27c6f038eb2b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `30km/h / mph (IsMetric)`
- **范围:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **步长:** `5`
- **显示单位:** `km/h / mph (IsMetric)`
- **菜单:** 駕駛控制 \> 啟動·自動 \> 自動巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoGasCancelSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoGasCancelSpeed -->

<!-- CARROT:SETTING:END AutoGasCancelSpeed -->
