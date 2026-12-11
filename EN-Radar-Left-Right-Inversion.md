<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="RadarTrackFlip" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Radar Left/Right Inversion

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN RadarTrackFlip -->
<a id="RadarTrackFlip"></a>

## Radar Left/Right Inversion

`RadarTrackFlip`

Corrects the lateral orientation of front radar tracks. 0: Normal (default) 1: Invert lateral position and velocity Does not apply to SCC, corner radar or vision. Affects both lead selection and radar display. No vehicle is inverted automatically; select only after confirming a left/right mismatch. Restart the vehicle or reboot the device after changing this setting.

<!-- CARROT:AUTO:BEGIN RadarTrackFlip -->
<!-- CARROT:AUTO:SOURCE facts="20a003f89d75a57fe87b50c4942c7973aa596ea2f403131ff85ee30cad7453f6" semantic="fe13dd059ab40e9446a95b08f546a34dbeeaa9257dd2b37a10c006b4cd92a561" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Normal (`0`)
- **Range:** Normal (`0`) ~ Invert left/right (`1`)
- **Step:** `1`
- **Options:** `0` Normal, `1` Invert left/right
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarTrackFlip -->

<!-- CARROT:MANUAL:BEGIN RadarTrackFlip -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END RadarTrackFlip -->

<!-- CARROT:SETTING:END RadarTrackFlip -->
