<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_DRIVE_MODE" param="MyDrivingModeAuto" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 駕駛模式: 自動

**菜单:** 駕駛控制 \> 巡航與車距 \> 加速特性 \> 駕駛模式

---

<!-- CARROT:SETTING:BEGIN MyDrivingModeAuto -->
<a id="MyDrivingModeAuto"></a>

## 駕駛模式: 自動

`MyDrivingModeAuto`

0:手動，1:普通↔安全，2:節能↔安全。接近停止前車時迅速進入安全模式，持續低速跟車也會進入。不滿足停車接近條件時，前車加速度超過1.0m/s²並持續約0.5秒即可返回。否則需確認交通持續恢復3秒或行駛中前方持續無車。不會自動選擇高速模式。

<!-- CARROT:AUTO:BEGIN MyDrivingModeAuto -->
<!-- CARROT:AUTO:SOURCE facts="2f0c5d2ca7755754f56e865fd02fc0ea6dd5d76fe6020d4b23d1f5a61adf6938" semantic="dcbd70b7f2fc32f8fd6f0c05b6dc419e2f570aaf43fd56d43544601486277c39" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 巡航與車距 \> 加速特性 \> 駕駛模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingModeAuto -->

<!-- CARROT:MANUAL:BEGIN MyDrivingModeAuto -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingModeAuto -->

<!-- CARROT:SETTING:END MyDrivingModeAuto -->
