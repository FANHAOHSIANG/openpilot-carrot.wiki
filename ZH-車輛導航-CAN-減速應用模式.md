<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車輛導航 CAN 減速應用模式

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 車輛導航 CAN 減速應用模式

`VehicleNaviCanControl`

僅在外部導航未連線時應用。外部導航連線期間，即使沒有當前引導專案也不使用原車導航。 選擇何時使用原車導航 CAN 的攝影機和減速帶實際距離進行減速。路徑匹配是指 vNAVI 的未來事件與當前計算路線及路徑一致。 0：停用 1：攝影機和減速帶始終應用 2：攝影機始終應用，減速帶僅在路徑匹配時應用 3：攝影機和減速帶僅在路徑匹配時應用 路徑資料超過兩秒未更新時按無路徑處理。車輛直接確認的當前攝影機狀態由 VehicleSpeedCameraControlMode 單獨控制。PV5 直接確認的區間測速狀態在模式 1～3 中保持有效。此為實驗功能，請僅在已驗證車輛上使用。 當前攝影機警告僅關聯速限相同且距離較近的候選；若只有同速限的遠處攝影機，則使用當前警告自身的虛擬距離。 支援 Kia EV4 的攝影機、減速帶距離和路徑資訊。區間平均車速聯動正在驗證中。按路徑應用的模式需要有效的當前路徑資訊。 接收相同原車導航距離格式的 Hyundai/Kia/Genesis CAN-FD 車輛均可使用，不按車型名稱限制。GV80 上確認的備用接收地址沿用現有判斷，包括路徑條件和 PV5 當前測速警告確認條件。

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="91b74b753f9b351ac62b34609f3d07b51b1c806b95441ede27b34281c6848ed2" semantic="dffebdda5466056327ab670a31cf7a6d6d9d450ffa3118d700db7ef3343acfc2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 停用 (`0`)
- **范围:** 停用 (`0`) ~ 攝影機和減速帶按路徑 (`3`)
- **步长:** `1`
- **选项:** `0` 停用, `1` 攝影機和減速帶始終應用, `2` 攝影機始終、減速帶按路徑, `3` 攝影機和減速帶按路徑
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
