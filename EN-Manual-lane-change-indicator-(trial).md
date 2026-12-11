<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Manual lane-change indicator (trial)

**Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## Manual lane-change indicator (trial)

`ManualLaneChangeIndicator`

Manual lane-change indication no longer excludes OEM left marking colours or centre-line classifications, or right road-edge clearance. The 5km/h minimum, driver intent, measured boundary approach, valid lane width, continuity and recent target-line confidence remain required. It never requests automatic steering. After a boundary attempt ends within two seconds, an independently confirmed same-side manual turn can create a new request; a fresh opposite boundary approach can rearm after one continuous dark second. Driver lever, opposite lamps, invalid inputs and cancellation retain priority; steering-feedback isolation remains. Centre-line approaches and movements beyond the road can also indicate. During an existing manual indication, a boundary observed within 0.5m in the last 0.25s can bridge up to 0.25s of retreat. A confirmed paired lane reassignment on Panda/SPAS uses the existing two-second minimum from first submission, with rearm measured from the confirmed crossing. Opposite driver steering, stalk intervention and invalid inputs still cancel immediately.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="511c110c0cc2b7927dad54fcb16fefd0a09a508468a9ef13cd44a1265d6625c3" semantic="93469c6e3800b31b651f0a48218f3c76d5c292c694ebe84b467b0d8302e919a1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
