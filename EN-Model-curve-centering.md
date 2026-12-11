<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANEMODE" param="ModelCurveCentering" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Model curve centering

**Menu:** Driving \> Steering \> Lane Mode

---

<!-- CARROT:SETTING:BEGIN ModelCurveCentering -->
<a id="ModelCurveCentering"></a>

## Model curve centering

`ModelCurveCentering`

On the CAN-FD IONIQ 5, gently correct the steering target toward lane center when laneless model steering predicts a path too close to the inside of a curve and both lane lines are reliable. Off by default.

<!-- CARROT:AUTO:BEGIN ModelCurveCentering -->
<!-- CARROT:AUTO:SOURCE facts="fd123e86dcc0f6988e6784b1d8b5113fbd4aedf5863892e133b0b5a84911aa17" semantic="558d65f3ac6c4b73e93776dbe7712f5864f3484c9988572835ab00d0ee39d125" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelCurveCentering -->

<!-- CARROT:MANUAL:BEGIN ModelCurveCentering -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ModelCurveCentering -->

<!-- CARROT:SETTING:END ModelCurveCentering -->
