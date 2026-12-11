<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="CenterToFrontRatio" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 重心位置比例

**菜单:** 駕駛控制 \> 轉向 \> 轉向手感

---

<!-- CARROT:SETTING:BEGIN CenterToFrontRatio -->
<a id="CenterToFrontRatio"></a>

## 重心位置比例

`CenterToFrontRatio`

0=車型預設值，其他值31~69%=軸距×比例。儲存後平滑生效，無需重啟。 預設：現代/起亞/捷尼賽思40%，豐田/雷克薩斯44%，馬自達41%，大眾45%，本田因車型而異。 入彎偏晚可小幅增加，入彎切向內側可小幅減小；效果因車道模式和車輛而異。 保持SAD和SR不變，一次只調一項。變差時恢復原值或0。

<!-- CARROT:AUTO:BEGIN CenterToFrontRatio -->
<!-- CARROT:AUTO:SOURCE facts="503a47a8b7196d0fe97123cb4cffd35149d90e50a579b6ea09c20a15b4c00aff" semantic="d4b6f043e043c24d9374dd5006cf59e51010c7c93b6c8104806d2ad6279229a8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0%`
- **范围:** `0%` ~ `69%`
- **步长:** `1`
- **显示单位:** `%`
- **菜单:** 駕駛控制 \> 轉向 \> 轉向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CenterToFrontRatio -->

<!-- CARROT:MANUAL:BEGIN CenterToFrontRatio -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CenterToFrontRatio -->

<!-- CARROT:SETTING:END CenterToFrontRatio -->
