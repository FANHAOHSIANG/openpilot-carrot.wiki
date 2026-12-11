<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle-received Speed Camera Deceleration(Always apply)

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## Vehicle-received Speed Camera Deceleration(Always apply)

`VehicleSpeedCameraControlMode`

Applies only when external navigation is disconnected. While external navigation is connected, stock navigation is excluded even without a current guidance item. Select how speed-camera enforcement speeds received over vehicle CAN are used for automatic deceleration. This does not affect speed-camera information received from Carrot Navi. 0: Disabled 1: Always apply regardless of accelerator input 2: Once vehicle-received camera deceleration has begun, a new accelerator press overrides the current event and keeps the highest speed reached during the override as its lower bound 3: Suspend vehicle-received speed-camera deceleration while the accelerator is pressed

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="1628aced3fd0b8a2ca4b1ec9bf27f0177064573471d0346dc5eab09bf1112de3" semantic="359f661b81f0010dfc820e94d6dfdce79827ded393ea8eb61b178d623417c8ac" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Always apply (`1`)
- **Range:** Disabled (`0`) ~ Suspend while accelerating (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always apply, `2` Accelerator decel override, `3` Suspend while accelerating
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->
