<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_C4_DIRECT" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# C4 Direct USB HUD

**Menu:** Display \> External HUD \> C4 Direct HUD

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## C4 Direct USB HUD

`ClusterHud`

0: Off 1: TURZX 9.2 inch Applies to a USB HUD connected to this device. A USB HUD connected to Jetson starts automatically regardless of this setting. The display turns off with ignition; HUD Debug controls always-on output. Supported Jetson runtimes receive HUD, navigation and signal information over USB during inference. Older receivers retain their Wi-Fi path until updated. Device output is 10 FPS, or 5 FPS with an active eGPU. Jetson targets 10 FPS.

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="620e1d23af766f47163a3a193563d5c2efdec363c1c85cc672e0e2949d865aca" semantic="85bfac8371c168f5589b03d487e9ceeb3384f04d384ce555c5f0c52012417719" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Off (`0`)
- **Range:** Off (`0`) ~ On (TURZX) (`1`)
- **Step:** `1`
- **Options:** `0` Off, `1` On (TURZX)
- **Menu:** Display \> External HUD \> C4 Direct HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
