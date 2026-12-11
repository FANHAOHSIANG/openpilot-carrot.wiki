<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaCanTrafficStop" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉 CAN 紅燈停車

**菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaCanTrafficStop -->
<a id="TeslaCanTrafficStop"></a>

## 特斯拉 CAN 紅燈停車

`TeslaCanTrafficStop`

預設關閉，修改後重啟。僅 Tesla Model 3/Y 且 openpilot 縱向已啟用時，使用新鮮 APP\_trafficControl 紅燈及小於126米的停止線補充停車約束。僅支援8位元組、米制、視覺來源協議，拒絕6位元組 DAS\_road。綠燈只解除本約束，不覆蓋其他障礙和人工停車。近距離變紅可能超出制動能力；訊號丟失或距離不一致會提示接管並請求既有軟退出。需核對實車協議和距離參考點，並在封閉場地驗證，不代表已透過道路驗收。

<!-- CARROT:AUTO:BEGIN TeslaCanTrafficStop -->
<!-- CARROT:AUTO:SOURCE facts="7402953632036e7afa1720f3a5a0915e1948133b5b14f92a2cdf0880c19ca999" semantic="04a9e0d8b2ac3ffdb43f4ea36537cf3594283bfb4eb9852803f6590758461d44" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 特斯拉專用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaCanTrafficStop -->

<!-- CARROT:MANUAL:BEGIN TeslaCanTrafficStop -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaCanTrafficStop -->

<!-- CARROT:SETTING:END TeslaCanTrafficStop -->
