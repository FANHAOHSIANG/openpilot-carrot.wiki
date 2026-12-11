<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DEVICE" param="CommaPedalEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Comma Pedal縱向控制

**菜单:** 車輛與硬體 \> 裝置硬體

---

<!-- CARROT:SETTING:BEGIN CommaPedalEnabled -->
<a id="CommaPedalEnabled"></a>

## Comma Pedal縱向控制

`CommaPedalEnabled`

允許在未配備ACC的車輛上透過Comma Pedal裝置進行縱向控制。僅適用於CC\_ONLY\_CAR車輛，且車輛的Cruise ready必須關閉。Cruise ready開啟時原廠巡航優先，無法使用Comma Pedal控制。

<!-- CARROT:AUTO:BEGIN CommaPedalEnabled -->
<!-- CARROT:AUTO:SOURCE facts="b0201a80d0e9f5adc361518773f9611a57d6f3273e97c6407ce8aadba9073921" semantic="524816045365a3a8b20a9cb3d13ad582ac0951ec21a5286cc84007bec5cea707" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 裝置硬體
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CommaPedalEnabled -->

<!-- CARROT:MANUAL:BEGIN CommaPedalEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CommaPedalEnabled -->

<!-- CARROT:SETTING:END CommaPedalEnabled -->
