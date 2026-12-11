<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviRearCameraHoldDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 後向攝影機透過後保持距離(m)

**菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機

---

<!-- CARROT:SETTING:BEGIN AutoNaviRearCameraHoldDistance -->
<a id="AutoNaviRearCameraHoldDistance"></a>

## 後向攝影機透過後保持距離(m)

`AutoNaviRearCameraHoldDistance`

外部導航報告後向測速或後向闖紅燈及測速攝影機（TMAP 75/76）時，透過攝影機後繼續在此距離內保持目標速度上限。在最後50米記錄位置，即使提示消失或切換到下一專案，仍按行駛距離跟蹤。單位為米；0關閉額外保持。增大數值會保持更遠，停車不消耗距離。斷開連線、偏離路線或導航會話變化時清除。原車CAN無法識別後向型別，因此此距離不適用於原車警告。倒數結束不代表保持結束。

<!-- CARROT:AUTO:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:AUTO:SOURCE facts="dc83411f3ecaf524d24e1f29183d89ad4e1160a983196225f4f67e6e127975ea" semantic="d4f769cbcdf63073febb7bee11a9e8a912ead9379d3cc0a810f6c052274b877f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `100m`
- **范围:** `0m` ~ `300m`
- **步长:** `10`
- **显示单位:** `m`
- **菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:SETTING:END AutoNaviRearCameraHoldDistance -->
