<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# DrivingMode:Init(3)

**Menu:** Driving \> Cruise & Gap \> Accel Profile \> Drive Mode

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## DrivingMode:Init(3)

`MyDrivingMode`

1: Eco - Maximum acceleration ×0.9, time gap ×1.1, lead response capped at 2. 2: Safe - Maximum acceleration ×0.8, time gap ×1.2, lead response capped at 3, with more allowance for earlier gentle braking. 3: Normal - Baseline acceleration and gap with the selected lead response. 4: High - Maximum acceleration ×1.2 with the selected response; traffic-light stopping is disabled. There is no separate mode-specific jerk adjustment. Mode gap allowance releases gradually. Lower response choices and 0 are never raised.

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="3d801ffe89a53da19c8cda06fc22b8ef6b716cf3f5e6574a128488258a3dd471" semantic="bef42a95d451c45796dc99d84972877f94aa98c2e2ea19b76f251dc88a41b263" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `3`
- **Range:** `1` ~ `4`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Accel Profile \> Drive Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->
