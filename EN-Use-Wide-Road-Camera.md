<!-- CARROT:GENERATED schema="1" locale="en" group="SYS_CAMERA" param="UseWideCamera" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Use Wide Road Camera

**Menu:** System \> Camera

---

<!-- CARROT:SETTING:BEGIN UseWideCamera -->
<a id="UseWideCamera"></a>

## Use Wide Road Camera

`UseWideCamera`

Enabled by default. Turn this off only on a device with a failed wide road camera. When off, camerad excludes the wide camera from synchronization and modeld reuses the narrow road image for both model inputs. Camera coverage and model performance may change. Reboot the device after changing.

<!-- CARROT:AUTO:BEGIN UseWideCamera -->
<!-- CARROT:AUTO:SOURCE facts="bba8c39aa4abcc26fa8e2c56288b801b81d8dff68cb4d81c6c2ac9c13154392d" semantic="07421f7123de8015a0e1a993720319fe18eaa0e77fb1d6a094b0530d7206891c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** System \> Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseWideCamera -->

<!-- CARROT:MANUAL:BEGIN UseWideCamera -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseWideCamera -->

<!-- CARROT:SETTING:END UseWideCamera -->
