<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponseTF4" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF4 跟車響應性

**菜单:** 駕駛控制 \> 巡航與車距 \> 車距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF4 -->
<a id="LeadAccelResponseTF4"></a>

## TF4 跟車響應性

`LeadAccelResponseTF4`

巡航車距4級的跟車響應性。-1使用通用值，0～5僅應用於此車距級別。可設定相同的基本TF和不同的響應。 先確定通用值或車距專用值，再應用模式限制：節能最高2，安全最高3，普通和高速保留所選值。較低值和0不會提高，也不會改寫儲存的設定。 額外餘量保持條件在TF距離（車速×TF＋停車距離）的1.2倍以內適用，在1.2至1.5倍之間逐步解除，達到1.5倍後無論前車速度如何都會回收餘量。 不單獨記憶制動開始時的車距，也不在停車後保持該距離。

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:AUTO:SOURCE facts="67bd3f863e14a6311a55f8524399294818beb007a3d3338a1dc0fd877444b30b" semantic="15eaf340cadfb42fb9623a62f3f1d2fd61bff1f9bb23caa14885eeb43e932b72" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 使用通用值 (`-1`)
- **范围:** 使用通用值 (`-1`) ~ 5 最大跟隨（測試） (`5`)
- **步长:** `1`
- **选项:** `-1` 使用通用值, `0` 0 從容跟隨, `1` 1 最柔和, `2` 2 平緩跟隨, `3` 3 均衡跟隨, `4` 4 快速跟隨, `5` 5 最大跟隨（測試）
- **菜单:** 駕駛控制 \> 巡航與車距 \> 車距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF4 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponseTF4 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF4 -->
