<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviCountDownMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 導航倒數模式

**菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機

---

<!-- CARROT:SETTING:BEGIN AutoNaviCountDownMode -->
<a id="AutoNaviCountDownMode"></a>

## 導航倒數模式

`AutoNaviCountDownMode`

外部導航連線期間僅使用外部導航距離，否則使用原車導航距離。連線狀態變化時重置之前的倒數。 0: 不使用, 1: 轉向點 + 速度, 2: 轉向點 + 速度 + 減速帶

<!-- CARROT:AUTO:BEGIN AutoNaviCountDownMode -->
<!-- CARROT:AUTO:SOURCE facts="5de5275fd8cac9d50c825f568672400283fbdf9eba659a1a0e01617fb9f281e3" semantic="ad15eb10cd40fbaacdad3dd4d4c04c6e33a5e121328c241aca3a09fd90796d66" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `2`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviCountDownMode -->

<!-- CARROT:MANUAL:BEGIN AutoNaviCountDownMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviCountDownMode -->

<!-- CARROT:SETTING:END AutoNaviCountDownMode -->
