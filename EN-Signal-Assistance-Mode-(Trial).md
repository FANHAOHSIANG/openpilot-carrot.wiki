<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Signal Assistance Mode (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## Signal Assistance Mode (Trial)

`SignalAssistMode`

0: Observer, display and assistance off. 1: Show recognition throughout driving, with alerts and a stopped-red departure veto. 2: Mode 1 plus moving preparation toward -0.5m/s² with qualified red evidence when no lead is within 50m. Either tracked lead at or within 50m cancels extra preparation; normal lead following remains. Once stopped, behavior is identical to mode 1. The stopped-red veto retains its stop memory only up to 5km/h and clears it above that speed. Preparation does not command a full stop. Night evidence requires two red lamps and road-direction support. Missing red or conflicting green cancels preparation. Display is independent of control activity; previous results are dim for at most two seconds, then unknown. Experimental and separate from the driving model; false and missed detections remain possible.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="a43464a5937561846e8097aa627495702629f1f80fdb37a2d6f089fd23a45262" semantic="3e36d15191883faca0eac8785a1f28d60e2bf80acf991a42102a37bd03886fb8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->
