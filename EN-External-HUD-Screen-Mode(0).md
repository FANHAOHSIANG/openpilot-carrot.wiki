<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Screen Mode(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## External HUD Screen Mode(0)

`ClusterHudScreenMode`

-1: 3D fullscreen 0: Default (navigation/driving report) 1: Debug 2: Debug (system) 3: Debug (graph1) 4: Debug (graph2) 5: Driving Report 6: External navigation fullscreen 7: Driving view + Nav map on right Onroad P prioritizes the parking screen; R shows a reverse reference based on EV6 geometry. Other gears and offroad restore the existing screen mode.

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="e256c650556651391b022f66cbea696f8e2f084b57ab3343c88fa86dcae9907b" semantic="b1ee76145282c420d36e484ff34b32b8727f1f448192cab7d9a4c3a570179536" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `-1` ~ `7`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
