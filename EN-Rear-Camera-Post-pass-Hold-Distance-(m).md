<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="AutoNaviRearCameraHoldDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Rear Camera Post-pass Hold Distance (m)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN AutoNaviRearCameraHoldDistance -->
<a id="AutoNaviRearCameraHoldDistance"></a>

## Rear Camera Post-pass Hold Distance (m)

`AutoNaviRearCameraHoldDistance`

When external navigation reports a rear speed or rear signal-and-speed camera (TMAP 75/76), retain the target-speed cap for this distance beyond the camera. The position is captured within the final 50 m and tracked by traveled distance even when guidance disappears or changes to the next item. Units are meters; 0 disables the extra hold. Increasing the value holds the cap farther beyond the camera. Stopping does not consume the distance. Disconnection, off-route status, or a new navigation session clears it. This distance does not apply to stock CAN warnings because their rear-camera type is not identified. Countdown completion does not end the speed hold.

<!-- CARROT:AUTO:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:AUTO:SOURCE facts="0d34fabd22461aed1d40b490ab12456a3acd64d7c317db298e889f6ae4853272" semantic="d4f769cbcdf63073febb7bee11a9e8a912ead9379d3cc0a810f6c052274b877f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100m`
- **Range:** `0m` ~ `300m`
- **Step:** `10`
- **Display unit:** `m`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:SETTING:END AutoNaviRearCameraHoldDistance -->
