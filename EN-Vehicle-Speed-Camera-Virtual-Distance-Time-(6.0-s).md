<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Speed Camera Virtual Distance Time (6.0 s)

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## Vehicle Speed Camera Virtual Distance Time (6.0 s)

`VehicleSpeedCameraDistanceTime`

Applies only when external navigation is disconnected. While external navigation is connected, stock navigation is excluded even without a current guidance item. Creates a virtual deceleration distance when the vehicle sends only a speed-camera enforcement speed without distance. The stored value uses 0.1-second units: 60 means 6.0 s and 62 means 6.2 s. Virtual distance (m) = enforcement speed (km/h) × configured time (s), so 62 produces 310 m at 50 km/h. A smaller value shortens the virtual distance, so deceleration may begin earlier or more strongly. Changes take effect within about one second while driving. Also applies on supported CAN-FD vehicles when no nearby distance matches the current warning. A new warning or limit change restarts the distance; once exhausted, the cap remains while the warning is active without repeatedly extending the virtual distance.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="bdbcb1a2ee624ab1c9bde6882d2e9872ccb7766abc83f714cbdb9fcaba2cc62a" semantic="bf63c484e3679f7e34afce867a05425a34f06476955e017630f7152a151c6e28" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `60`
- **Range:** `10` ~ `200`
- **Step:** `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
