<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_LEVER" param="LaneChangeLeverWait" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 單觸變換車道請求等待 5 次閃爍

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 撥杆操作

---

<!-- CARROT:SETTING:BEGIN LaneChangeLeverWait -->
<a id="LaneChangeLeverWait"></a>

## 單觸變換車道請求等待 5 次閃爍

`LaneChangeLeverWait`

僅限現代 CAN-FD（0x3C1 撥杆訊號）。單觸撥杆後若變換車道未立即獲批（BSD、側方車輛、車道線等原有判斷），從撥杆起保持轉向燈並等待 5 次閃爍（約 4 秒）。期間解除則變換車道，否則放棄請求，剩餘閃爍不會再觸發。鎖定撥杆時照舊持續等待。

<!-- CARROT:AUTO:BEGIN LaneChangeLeverWait -->
<!-- CARROT:AUTO:SOURCE facts="0b80a860cca1e23301237862b08fb91712dd47282a2d810a1a4dc0fd9348e7a8" semantic="086b2ee96f81515c184785912349961e7990a0413bdd1605d968c2d96934f8a5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 撥杆操作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeLeverWait -->

<!-- CARROT:MANUAL:BEGIN LaneChangeLeverWait -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LaneChangeLeverWait -->

<!-- CARROT:SETTING:END LaneChangeLeverWait -->
