<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ModelDesireIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型意圖轉向燈（試驗）

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮

---

<!-- CARROT:SETTING:BEGIN ModelDesireIndicator -->
<a id="ModelDesireIndicator"></a>

## 模型意圖轉向燈（試驗）

`ModelDesireIndicator`

重複確認模型轉彎或變換車道機率至少50%，且優於直行和反方向時顯示轉向燈。轉彎至少10km/h，變換車道至少30km/h，並要求橫向控制啟用；不新增自動轉向請求。 預設關閉，僅支援協議匹配的USB2CAN、BLE或Panda/SPAS輸出及自動轉向燈模式1或2；實車驗證另行進行。 在30 km/h及以上，若模型最近兩個預測時點對同一方向變換車道的機率均不低於65%，且測得的兩側車道線位置都顯示車輛正在向該側靠近，也可請求轉向燈。僅有預測不會觸發，也不請求轉向。 預測觸發後，若分叉處車道變寬，但模型意圖與實際移動仍一致，則保持同一請求。意圖減弱或反向時結束分叉保持；巡航 CANCEL 會立即解除保持請求。 模型轉彎指示還要求同向轉角至少15度及實際車身旋轉至少3度/秒。行駛中轉彎機率低於30%且方向盤在±10度內穩定0.4秒後結束保持。 當前變換車道機率觸發也要求兩側實測邊界在0.30至0.55秒內各向目標方向移動至少0.15米，且目標邊界距離不超過1.5米，以抑制細小邊界抖動和殘留模型機率導致的指示。 支援的Panda/SPAS輸出使用相同設定和判斷，適用於ECAN上確認SPAS 0x165（24位元組）、0x16A（32位元組）及撥杆0x3C1（8位元組）的攝影機SCC CAN-FD配置，不按車型名稱限制。

<!-- CARROT:AUTO:BEGIN ModelDesireIndicator -->
<!-- CARROT:AUTO:SOURCE facts="4bc855c033dc7bb1bea82ed5adefd5eb8f0da154202b0f6713c5cb9691351b13" semantic="ccd449c3be48b1557571a44581133b5201039cc9e7778f24505f154b7b3489f5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelDesireIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelDesireIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ModelDesireIndicator -->

<!-- CARROT:SETTING:END ModelDesireIndicator -->
