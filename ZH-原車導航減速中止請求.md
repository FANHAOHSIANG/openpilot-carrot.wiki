<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviDecelCancel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原車導航減速中止請求

**菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancel -->
<a id="VehicleNaviDecelCancel"></a>

## 原車導航減速中止請求

`VehicleNaviDecelCancel`

僅在外部導航未連線時應用（原車導航 CAN）。啟用後，在 openpilot 啟用（約 18km/h 以上）且下方已啟用的型別正在減速時，按一次巡航 + 鍵或輕踩油門（踩下不足 0.4 秒後鬆開）即中止該處減速。此輸入不會提高設定速度（+1 和輕踩油門 +10 均不生效）。中止只適用於該攝影機或減速帶，下一個仍會減速。闖紅燈、後向攝影機和區間測速不能中止；固定攝影機僅在其詳細項單獨開啟時可中止。在詳細項中按型別（箱式攝影機、移動區間、減速帶、固定攝影機）分別開關。

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:AUTO:SOURCE facts="36bf4f9f6c0a260e6568a6591558cbc6febf9f73eba010151e1926eabddec152" semantic="07357b57db0f3967cb39f5cdac4c019e08818f9461610aab1b6f5b859a086174" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 原車導航 (vNAVI) \> 測速·區間·學區
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancel -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancel -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancel -->
