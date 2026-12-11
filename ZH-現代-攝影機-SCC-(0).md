<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_HYUNDAI" param="HyundaiCameraSCC" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 現代: 攝影機 SCC (0)

**菜单:** 車輛與硬體 \> 現代·起亞

---

<!-- CARROT:SETTING:BEGIN HyundaiCameraSCC -->
<a id="HyundaiCameraSCC"></a>

## 現代: 攝影機 SCC (0)

`HyundaiCameraSCC`

1: 縱向控制車輛, 2: 巡航狀態同步 (CAN-FD 車輛), 3: 原廠巡航 (CANFD 縱向線束) 關閉時，若在攝影機匯流排上檢測到 SCC，發生 CAN 錯誤時會提示啟用此設定。已配置攝影機 SCC 的車型除外。 CAN-FD CameraSCC 使用 openpilot 縱向控制並啟用角雷達時，在 CAN 有效、D 擋、鬆開制動且車速超過 10.8 km/h 的條件下，會週期性請求開啟原廠 SCC MAIN。此功能獨立於 AutoEngage 和 Carrot 巡航啟用狀態，MAIN 開啟後停止該請求。SET 和停車後恢復請求仍要求 Carrot 巡航處於啟用狀態。 CAN-FD CameraSCC 使用 openpilot 縱向控制時，用於儀表顯示的原廠 SCC MAIN 狀態與 Carrot 啟用意圖分別處理。轉向啟用遵循 AutoEngage 初始設定及現有駕駛員按鍵設定。

<!-- CARROT:AUTO:BEGIN HyundaiCameraSCC -->
<!-- CARROT:AUTO:SOURCE facts="623ae3962e3f126f448275cb2778b818347904972a4b1ae8ee0ecd0b89165cb5" semantic="314866633ac034ed60e7e82987e05d1f0e472aa195deecb11a063b89153791c1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 車輛與硬體 \> 現代·起亞
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END HyundaiCameraSCC -->

<!-- CARROT:MANUAL:BEGIN HyundaiCameraSCC -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END HyundaiCameraSCC -->

<!-- CARROT:SETTING:END HyundaiCameraSCC -->
