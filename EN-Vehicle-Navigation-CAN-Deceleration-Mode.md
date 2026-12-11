<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Navigation CAN Deceleration Mode

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## Vehicle Navigation CAN Deceleration Mode

`VehicleNaviCanControl`

Applies only when external navigation is disconnected. While external navigation is connected, stock navigation is excluded even without a current guidance item. Select when exact stock-navigation CAN camera and bump distances are used for deceleration. Route match means the vNAVI future event matches the currently calculated route and path. 0: Disabled 1: Always use cameras and bumps 2: Always use cameras; use bumps only on the calculated route 3: Use cameras and bumps only on the calculated route Route data older than two seconds is treated as no route. Current camera states confirmed directly by the vehicle are controlled separately by VehicleSpeedCameraControlMode. A directly confirmed PV5 section remains active in modes 1–3. Experimental; use only on a validated vehicle. A current camera warning uses only a nearby distance candidate with the same limit; if only a distant same-speed camera exists, it uses the current warning's own virtual distance. Kia EV4 camera and speed-bump distances and route information are supported. Section average-speed integration is undergoing validation. Route-dependent modes require valid current-route information. Hyundai/Kia/Genesis CAN-FD vehicles receiving the same stock-navigation distance format use this support regardless of model name. The alternate address confirmed on the GV80 shares the existing policy, including route requirements and the PV5 current-warning requirement.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="df1449c649a903ee6e9061fca6441907fbf9f900c4e0bf90614f8a91ce8c66b3" semantic="dffebdda5466056327ab670a31cf7a6d6d9d450ffa3118d700db7ef3343acfc2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ Camera & bump on route (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always camera & bump, `2` Camera always, bump on route, `3` Camera & bump on route
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
