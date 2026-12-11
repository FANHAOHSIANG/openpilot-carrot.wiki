<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ManualTurnIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手動轉彎轉向燈（試驗）

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮

---

<!-- CARROT:SETTING:BEGIN ManualTurnIndicator -->
<a id="ManualTurnIndicator"></a>

## 手動轉彎轉向燈（試驗）

`ManualTurnIndicator`

結合駕駛員轉向力、方向盤轉動及車輛實際旋轉識別左右轉彎，獨立於ATC，支援車道線不清晰的路口。起始速度5–60km/h，同向轉向力持續0.15秒，轉角至少42度且增加22度，並確認同向車身旋轉。方向盤回到±15度且旋轉穩定、駕駛員反向轉向或持續30秒後結束。預設關閉，適用於協議匹配的USB2CAN、BLE或Panda/SPAS裝置及自動轉向燈模式1或2。停車場轉彎也可能觸發，彎道及避讓動作可能誤觸發，實車燈光驗證待完成。 手動變換車道指示期間滿足同向手動轉彎條件時，延續原請求並按轉彎完成條件跟蹤。 路口邊界位置跳變不會重置透過駕駛員轉向力、轉角增加和實際旋轉確認的手動轉彎。D擋確認靜止時，零附近的微小負速度估計不會終止已建立的指示。 支援的Panda/SPAS輸出使用相同設定和判斷，適用於ECAN上確認SPAS 0x165（24位元組）、0x16A（32位元組）及撥杆0x3C1（8位元組）的攝影機SCC CAN-FD配置，不按車型名稱限制。 手動變換車道和轉彎正常提前完成時，Panda/SPAS從首次傳送請求起至少保持2秒。實際撥杆操作、取消、輸入或車道錯誤會立即結束請求。實際閃爍次數取決於車輛。 手動轉彎因反向轉向結束後，速度不低於10km/h時可保留下一次反向轉彎的近期轉向證據。僅銜接重新允許點燈前0.25秒的角度變化，仍需等待2秒、雙燈連續熄滅1秒及當前同向轉向。保留意圖3秒後失效，不重置普通的新轉向檢測。 邊界接近指示在兩秒內因回退或車道重新分配結束後，可獨立確認同向手動轉彎。結束時須仍向同側轉向，並在三秒內以至少10km/h滿足新的角度增長和車身旋轉條件。撥杆、取消和無效輸入阻止此恢復。 若轉彎條件在重新點亮等待期間已確認，且方向盤已到達轉角峰值，在同向駕駛員扭矩與車身旋轉持續時，可保留峰值後最多0.3秒、5度以內的輕微回正。原有等待時間不變；允許點亮後轉角再次增大時使用普通檢測。扭矩釋放、反向扭矩或道路彎道判定會清除峰值記憶。

<!-- CARROT:AUTO:BEGIN ManualTurnIndicator -->
<!-- CARROT:AUTO:SOURCE facts="261179c2ec95d7d6c3b77a04ad2c92ab43b1054c910652156aa633ae2d60b7ae" semantic="288f3cc02e0a0f265adab3f7779f6eb1aad8cbeab676b4e804a802e4e94cf77d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualTurnIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualTurnIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ManualTurnIndicator -->

<!-- CARROT:SETTING:END ManualTurnIndicator -->
