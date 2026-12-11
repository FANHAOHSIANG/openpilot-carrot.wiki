<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DriverMonitoringEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Enable Driver Monitoring (Exception)

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringEnabled -->
<a id="DriverMonitoringEnabled"></a>

## Enable Driver Monitoring (Exception)

`DriverMonitoringEnabled`

Enabled by default, and leaving it enabled is recommended. This exception is intended only for devices without a DM camera or with a failed DM camera that cannot provide normal driver monitoring. Turning it off disables the normal-driving DM model and alerts, monitoring-triggered force deceleration, and lockout. Driving without driver monitoring may violate applicable laws, vehicle requirements, or terms of use; turn it off only after checking the requirements and accepting the safety responsibility.

<!-- CARROT:AUTO:BEGIN DriverMonitoringEnabled -->
<!-- CARROT:AUTO:SOURCE facts="cf841ee8e2d6c91ba9258ad16333542e46cd9d96d436e2b10c90dceced35a98f" semantic="95d012be7d74f86297f26cdbe59d621973d0a1dea593fb44ad3a3b16754d7953" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Driver Monitor
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringEnabled -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DriverMonitoringEnabled -->

<!-- CARROT:SETTING:END DriverMonitoringEnabled -->
