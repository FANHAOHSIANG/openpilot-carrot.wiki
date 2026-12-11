<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_START" param="AlwaysLateral" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 全時橫向控制

**菜单:** 駕駛控制 \> 啟動·自動 \> 起步動作

---

<!-- CARROT:SETTING:BEGIN AlwaysLateral -->
<a id="AlwaysLateral"></a>

## 全時橫向控制

`AlwaysLateral`

即使巡航未啟用，也允許橫向控制。 系統啟動後，首次確認所需輸入就緒前不執行轉向。一旦透過，此啟動檢查不再阻斷；現有行駛中安全處理保持不變。 Tesla 在實際靜止時可以轉向；低速移動時仍遵守最低轉向速度限制。 有車輛 CAN 擴充套件的 Tesla，每次獨立三指觸屏立即切換此設定，不再切換實驗模式。關閉不等於解除已啟用巡航中的轉向控制。 確認持續的 CAN 控制器錯誤或反覆出現的 Casper 前方安全系統故障時，會發出警報並停止全時轉向；故障解除前不能重新啟用。 0: 關閉, 1: 開啟

<!-- CARROT:AUTO:BEGIN AlwaysLateral -->
<!-- CARROT:AUTO:SOURCE facts="2679e4ef766e273b952f20b30617881a5edf39122a46fcf2a0eb817ba95942bc" semantic="4fa72bc538b4134dc7374fbc4b9846d9187f60ceee4855b126dcdea56d9e975a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 啟動·自動 \> 起步動作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AlwaysLateral -->

<!-- CARROT:MANUAL:BEGIN AlwaysLateral -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AlwaysLateral -->

<!-- CARROT:SETTING:END AlwaysLateral -->
