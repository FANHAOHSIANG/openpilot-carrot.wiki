<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉自動轉向燈

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## 特斯拉自動轉向燈

`TeslaAutoTurnSignals`

僅適用於車輛 CAN 與真實撥杆有效的 Model 3/Y。不再導航提前打轉彎燈，用實測航向和回正判定完成；僅已確認點亮的轉彎可在新鮮許可權下停車等待，保留變換車道準備亮燈。駕駛員優先，不增加轉向或起步許可權。預設關閉，修改後需重啟。未經封閉場地實車驗證，不應用於公共道路。

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="3596ac9d49e63b17e1c0fdfff784acb6d6c1e8d4322e10bf680d348f6e060c8a" semantic="e4e1dbd7708a0a0323e9a45eef9d3e8aa4f90aed18b960b4b06c5a84fdb5603d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->
