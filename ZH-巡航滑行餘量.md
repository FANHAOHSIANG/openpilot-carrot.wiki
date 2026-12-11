<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CruiseCoastingPercent" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 巡航滑行餘量

**菜单:** 駕駛控制 \> 巡航與車距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CruiseCoastingPercent -->
<a id="CruiseCoastingPercent"></a>

## 巡航滑行餘量

`CruiseCoastingPercent`

0%保持原有控制。在超過設定速度時減弱巡航減速，接近餘量上限時恢復減速。不提高設定速度，也不關閉SCC。僅在無前車、停車或外部速度控制介入的普通巡航中生效。

<!-- CARROT:AUTO:BEGIN CruiseCoastingPercent -->
<!-- CARROT:AUTO:SOURCE facts="a1ec0ca1ff677592752e841da4fadc8f0b188c59685b4bd1094def180ff1297a" semantic="152e1b045b50cfe21b33ba347caf9fa5a6bd828c5cb7ab512c23c07a5751b347" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0%`
- **范围:** `0%` ~ `10%`
- **步长:** `1`
- **显示单位:** `%`
- **菜单:** 駕駛控制 \> 巡航與車距 \> Carrot巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseCoastingPercent -->

<!-- CARROT:MANUAL:BEGIN CruiseCoastingPercent -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CruiseCoastingPercent -->

<!-- CARROT:SETTING:END CruiseCoastingPercent -->
