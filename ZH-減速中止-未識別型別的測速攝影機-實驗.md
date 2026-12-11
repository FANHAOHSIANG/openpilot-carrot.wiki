<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelUnknown" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 減速中止：未識別型別的測速攝影機 \[實驗\]

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelUnknown -->
<a id="VehicleNaviDecelCancelUnknown"></a>

## 減速中止：未識別型別的測速攝影機 \[實驗\]

`VehicleNaviDecelCancelUnknown`

減速中止請求開啟時，允許用巡航 + 鍵或輕踩油門中止原車導航測速警告中未收到或無法解析攝影機型別預告（CAN 未接收/未處理）的警告的減速（實驗功能）。由於型別未知，可能包含無預告的闖紅燈或測速攝影機，因此預設關閉，即使開啟上級也需單獨開啟。30km/h 及以下的警告（兒童·老人保護區等）和區間測速中不適用。中止後若匹配到闖紅燈、後向或固定預告，則遵循該型別的規則。

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:AUTO:SOURCE facts="5451ab8f336bc7cb289116a3bc060564ed576fa388c8b1c292e48f02e8948e50" semantic="a90afe4abc086c1b067ebd5842a9d4b62018b57a4775268e06bd5c62831e28de" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelUnknown -->
