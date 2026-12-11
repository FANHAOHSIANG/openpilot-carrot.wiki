<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉自動滾輪調速

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## 特斯拉自動滾輪調速

`TeslaAutoSpeedLimit`

默認關閉，修改後需完整重啟。支持的 Tesla 需額外車輛 CAN 及 alpha 縱向控制；巡航與 carrotpilot 已激活時，按原車 DAS 限速以每次1km/h或1mph調整巡航設定速度。關閉不配置自動滾輪發送及對應 Panda 權限，手動滾輪保留。此前自動啟用的車輛現在也必須打開此開關。導航／Carrot 速度控制激活時仍調整設定速度，實際行駛目標仍受現有導航減速限制約束。手動滾輪暫停自動調速；1秒內先向一側再向反側滾動，或退出後重新激活可恢復。保留剎車、輸入過期及無反饋保護；不代表實車或道路驗收。

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="83f777ad83c7bd229e3fe4b941e033fb919c845481be20f940e1db8aba88a225" semantic="1fe4ea4989f6fc4da8f5a19c3c70db9749b8270ea78c3fcc38eb53c3a00d5bee" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
