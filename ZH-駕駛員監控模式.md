<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 駕駛員監控模式

**菜单:** 車輛與硬體 \> 駕駛員監控

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## 駕駛員監控模式

`DriverMonitoringMode`

0：標準；1：實驗。實驗模式可能違反法規，僅限受控測試。無攝影機時基礎警告為15/30/45秒；實驗模式在確認的空曠直道上為30/60/90秒。周圍從無移動車輛變為首次確認有移動車輛時，才啟用20秒標準監測。持續觀測或新增車輛不會延長，之後恢復實驗監測。此期間停止攝影機操作寬限、特殊前方注視重置和檢測放寬，並結束此前寬限。有攝影機的0模式保留comma行為；1模式為10/16/26秒，空曠道路為20/32/52秒，頭部姿態容差增加20%。駕駛員或藍芽按鍵操作重置計時，推遲攝影機警告45或90秒後開始攝影機監控；這也會延遲睏倦、閉眼和手機警告。連續2秒明確注視前方可重置攝影機計時。操作不能解除最高警告或鎖定。攝影機故障自動切換為操作監控。標準模式不保證合法認證。模式更改無需重啟，約每0.5秒實時應用。切換保留累計監控時間、警告次數和鎖定，並結束此前的操作寬限及連續前方注視判定。 現代/起亞/捷尼賽思CAN-FD中不按車型名稱限制、透過格式、校驗和、計數器及新鮮度驗證的原始STEER\_TOUCH\_2AF觸控在攝影機不可用時持續重置操作計時；攝影機正常的1模式僅將新接觸視為操作，0模式保持原樣。 共同例外：無論攝影機是否可用，兩種模式均在有效訊號持續確認P擋、完全靜止及輔助駕駛解除1秒後重置累計警告和鎖定。僅零速或關閉再開啟不能解除，必須手動重新啟用。

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="0e888edffba10d0c5be77d4348111047562a6324c1e1b46a2ef970635d178fdc" semantic="377321c444058509081b35e58d8b75e0448f5910bfd14394143526ecce744b5e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 標準 (`0`)
- **范围:** 標準 (`0`) ~ 實驗（僅供測試） (`1`)
- **步长:** `1`
- **选项:** `0` 標準, `1` 實驗（僅供測試）
- **菜单:** 車輛與硬體 \> 駕駛員監控
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringMode -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->
