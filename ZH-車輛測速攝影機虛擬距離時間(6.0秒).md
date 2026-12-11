<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 車輛測速攝影機虛擬距離時間（6.0秒）

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 車輛測速攝影機虛擬距離時間（6.0秒）

`VehicleSpeedCameraDistanceTime`

僅在外部導航未連線時應用。外部導航連線期間，即使沒有當前引導專案也不使用原車導航。 當車輛僅傳送測速攝影機執法速度而沒有距離時，建立虛擬減速距離。儲存值以0.1秒為單位：60表示6.0秒，62表示6.2秒。虛擬距離（米）= 執法速度（km/h）× 設定時間（秒），因此在50 km/h時，62會生成310米。設定值越小，虛擬距離越短，因此可能會更早或更強地開始減速。更改後的值會在行駛中約1秒內生效。 支援的CAN-FD車輛在沒有與當前警告匹配的近處距離時也適用。新警告或速限變化會重新開始計算；距離耗盡後，只要警告仍有效就保持速限，不會反覆延長虛擬距離。

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="0fdf44a24eaa8e011e743a20a6b32dbd4a8379854d854f4577e4609034f3fdf6" semantic="bf63c484e3679f7e34afce867a05425a34f06476955e017630f7152a151c6e28" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `60`
- **范围:** `10` ~ `200`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
