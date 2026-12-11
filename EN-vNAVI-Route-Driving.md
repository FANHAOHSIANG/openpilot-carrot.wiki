<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI Route Driving

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI Route Driving

`VehicleNaviRouteDrive`

Use compatible stock guidance for ATC and a local route synthesized from map roads. Off by default; external navigation takes priority. Hyundai/Kia CAN-FD prioritizes valid 24-byte TBT; cars without TBT can also use clear left/right turns on a selected ADASIS route. Unguided predicted paths are excluded; recalculation, cancellation and expired reception discard candidates. Support depends on protocol rather than model name. This does not recover the entire stock route.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="bd791b385df8b7864bc9fafa77dd76afbff71a7d9402db2674bb039cccc655b7" semantic="aa906fb7c1c88e063bce8738c5ea2e0042658ec11bf87e1b9b58a5830ed7c079" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
