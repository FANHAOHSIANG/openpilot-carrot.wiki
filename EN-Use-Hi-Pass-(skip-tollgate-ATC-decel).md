<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="UseHiPass" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Use Hi-Pass (skip tollgate ATC decel)

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN UseHiPass -->
<a id="UseHiPass"></a>

## Use Hi-Pass (skip tollgate ATC decel)

`UseHiPass`

When enabled, disables ATC deceleration at tollgates so speed is left to lead following, curve control, and the driver. When off, uses the existing road-limit tollgate deceleration.

<!-- CARROT:AUTO:BEGIN UseHiPass -->
<!-- CARROT:AUTO:SOURCE facts="61e5f4df07e7001a623685da530175e5065b68cef3a05b890bf31552487ff9a1" semantic="31bf5c7fe47ee54d54726b027caf23a4250cdfba8caaf009421ffc910c3579f0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseHiPass -->

<!-- CARROT:MANUAL:BEGIN UseHiPass -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseHiPass -->

<!-- CARROT:SETTING:END UseHiPass -->
