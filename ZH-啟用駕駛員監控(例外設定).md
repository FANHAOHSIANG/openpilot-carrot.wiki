<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DM" param="DriverMonitoringEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 啟用駕駛員監控（例外設定）

**菜单:** 車輛與硬體 \> 駕駛員監控

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringEnabled -->
<a id="DriverMonitoringEnabled"></a>

## 啟用駕駛員監控（例外設定）

`DriverMonitoringEnabled`

預設開啟，建議保持開啟。此例外選項僅供未安裝 DM 攝影機，或 DM 攝影機故障而無法正常進行駕駛員監控的裝置使用。關閉後，正常行駛時的 DM 模型與警告、監控觸發的強制減速及鎖定都會停用。未啟用駕駛員監控時駕駛，可能違反所在地法律、車輛要求或使用條件；請僅在確認適用要求並承擔安全責任後關閉。

<!-- CARROT:AUTO:BEGIN DriverMonitoringEnabled -->
<!-- CARROT:AUTO:SOURCE facts="774c7f058070cdc88d66923509e801374f271a1535bf47b745f423123d31f4e3" semantic="95d012be7d74f86297f26cdbe59d621973d0a1dea593fb44ad3a3b16754d7953" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 駕駛員監控
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringEnabled -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DriverMonitoringEnabled -->

<!-- CARROT:SETTING:END DriverMonitoringEnabled -->
