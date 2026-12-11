<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANEMODE" param="UseLaneLineSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車道線: 速度 (0)

**菜单:** 駕駛控制 \> 轉向 \> 車道模式

---

<!-- CARROT:SETTING:BEGIN UseLaneLineSpeed -->
<a id="UseLaneLineSpeed"></a>

## 車道線: 速度 (0)

`UseLaneLineSpeed`

超過設定速度時使用車道模式。模型速度軌跡的起點低於實測車速的70%，或終點低於起點的70%時，暫時切換為無車道線模式；正常條件持續約1秒後才可恢復。

<!-- CARROT:AUTO:BEGIN UseLaneLineSpeed -->
<!-- CARROT:AUTO:SOURCE facts="07e70936e9b5f3de2e16e3b82a0d07b85ff1484da5db8fe93c862a3a76ac8091" semantic="687a47fd92ce1f5a23ce8f8c94baa58f326faec3824be0b45eac58c1116c2551" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h / mph (IsMetric)`
- **范围:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **步长:** `1`
- **显示单位:** `km/h / mph (IsMetric)`
- **菜单:** 駕駛控制 \> 轉向 \> 車道模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseLaneLineSpeed -->

<!-- CARROT:MANUAL:BEGIN UseLaneLineSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseLaneLineSpeed -->

<!-- CARROT:SETTING:END UseLaneLineSpeed -->
