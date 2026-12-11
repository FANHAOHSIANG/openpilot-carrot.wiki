<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Turn-signal lever selects turn / lane change (km/h, 0=off)

**Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## Turn-signal lever selects turn / lane change (km/h, 0=off)

`BlinkerLatchedTurn`

Hyundai CAN-FD only (0x3C1 lever signal). 0 = off. At or below the set speed a one-touch (half) press, then latching the lever after the lamp has lit, gone dark and lit again, means a left/right turn; a plain latch or a one-touch press means a lane change; no lane change starts while the lever is still in the one-touch position (a latch passes through it for about 0.1 s). Above the set speed any lever input, latched included, is a lane change.

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="6c1187188588b9255eedfef9034d905b65595626ad7dc709c269b7ba9c436a15" semantic="566b470d492bb21679ac3a9f89bf1e61c62cad071008ec3b1f8eb3e8121a90ba" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0km/h`
- **Range:** `0km/h` ~ `80km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->
