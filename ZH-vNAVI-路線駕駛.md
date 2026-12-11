<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 路線駕駛

**菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 路線駕駛

`VehicleNaviRouteDrive`

將兼容的原車導航提示用於ATC及基於地圖道路構建的局部路線。默認關閉，外部導航優先。現代/起亞CAN-FD優先使用有效24字節TBT；沒有TBT的車輛也可使用ADASIS已選導航路線中的明確左轉或右轉。不使用無目的地的預測路線，重新規劃、取消導航或接收超時會清除候選。按協議而非車型判斷兼容性，不恢復原車完整路線。

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="ffebfc8121e0b9bfcb665025009ec5c4b4b7145ff6e945138f24fa52bdf197e7" semantic="aa906fb7c1c88e063bce8738c5ea2e0042658ec11bf87e1b9b58a5830ed7c079" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** ATC · 自動轉向 \> 原車導航 ATC \> TBT · ATC 聯動
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
