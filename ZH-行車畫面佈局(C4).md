<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 行車畫面佈局(C4)

**菜单:** 顯示 \> 亮度與檢視

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## 行車畫面佈局(C4)

`ShowModelView`

選擇 C4 行車畫面的攝影機影片和車道線/行駛路徑圖形。車道線/路徑圖形包含前車標記。 不受亮度設定影響，行車中更改後約 5 秒內生效。 即使隱藏兩者，速度和警告仍會顯示。連線外部 HUD 時，優先遵循“外部 HUD 連線時本機攝影機”設定。

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="1795e269b5e407c19473177af064664f79bfdd172b168ce6f6d27f2e51d4eb83" semantic="6320f2a4fa0a2f8d69c2c9186d94f027a635a2520657642be0ffd118de506d54" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 攝影機 + 車道線/路徑 (`0`)
- **范围:** 0 攝影機 + 車道線/路徑 (`0`) ~ 3 隱藏兩者 (`3`)
- **步长:** `1`
- **选项:** `0` 0 攝影機 + 車道線/路徑, `1` 1 僅攝影機, `2` 2 僅車道線/路徑, `3` 3 隱藏兩者
- **菜单:** 顯示 \> 亮度與檢視
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
