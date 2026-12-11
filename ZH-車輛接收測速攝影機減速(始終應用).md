<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車輛接收測速攝影機減速（始終應用）

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## 車輛接收測速攝影機減速（始終應用）

`VehicleSpeedCameraControlMode`

僅在外部導航未連線時應用。外部導航連線期間，即使沒有當前引導專案也不使用原車導航。 選擇如何將透過車輛 CAN 接收的測速攝影機執法速度用於自動減速。此設定不影響從 Carrot Navi 接收的測速攝影機資訊。 0：停用 1：無論加速踏板輸入如何都始終應用 2：車輛接收的攝影機減速開始後，新踩下加速踏板會忽略當前事件，並將覆蓋期間達到的最高車速保持為減速下限 3：踩下加速踏板期間暫停車輛接收的測速攝影機減速

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="644de243db356f31b2081d3402f7956686ecfed103f0a17e5e28945f45c904d0" semantic="359f661b81f0010dfc820e94d6dfdce79827ded393ea8eb61b178d623417c8ac" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 始終應用 (`1`)
- **范围:** 停用 (`0`) ~ 加速時暫停 (`3`)
- **步长:** `1`
- **选项:** `0` 停用, `1` 始終應用, `2` 加速踏板忽略減速, `3` 加速時暫停
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->
