<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ModelPathIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型路徑轉向燈（試驗）

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮

---

<!-- CARROT:SETTING:BEGIN ModelPathIndicator -->
<a id="ModelPathIndicator"></a>

## 模型路徑轉向燈（試驗）

`ModelPathIndicator`

車速至少30km/h，模型未來1至3秒路徑持續越過彎曲車道邊界，且控制曲率方向一致時顯示轉向燈。要求目標線置信度至少10%、連續邊界及重複觀測。排除左側中央線及右側道路邊緣，不新增自動轉向請求。 預設關閉，僅支援協議匹配的USB2CAN、BLE或Panda/SPAS輸出及自動轉向燈模式1或2；實車驗證另行進行。 支援的Panda/SPAS輸出使用相同設定和判斷，適用於ECAN上確認SPAS 0x165（24位元組）、0x16A（32位元組）及撥杆0x3C1（8位元組）的攝影機SCC CAN-FD配置，不按車型名稱限制。

<!-- CARROT:AUTO:BEGIN ModelPathIndicator -->
<!-- CARROT:AUTO:SOURCE facts="94e2669f12d61ea831c0e5940ca3725427b5e751e3ee6798607c2aedc4a21506" semantic="8ad4acc793b1e11096f86db0e02a3be70783422fc2864c6db48b99032e7861c3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelPathIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelPathIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ModelPathIndicator -->

<!-- CARROT:SETTING:END ModelPathIndicator -->
