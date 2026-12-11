<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_C4_DIRECT" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 啟用 C4 直連 HUD

**菜单:** 顯示 \> 外接 HUD \> C4 直連 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## 啟用 C4 直連 HUD

`ClusterHud`

0：關閉 1：TURZX 9.2 吋 適用於直接連接本機的 USB HUD。連接 Jetson USB 的 HUD 會自動啟動，不受此設定影響。熄火時關閉螢幕；HUD 除錯設定控制常亮。支援的 Jetson 執行環境在推理期間透過 USB 接收 HUD、導航及號誌資訊；較舊的接收端在更新前保留 Wi-Fi 路徑。本機輸出為 10 FPS，eGPU 啟用時為 5 FPS；Jetson 目標為 10 FPS。

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="ce003adb043517d3614f6723b43b0a223f19efc0901ac7c625a25e1544953c6f" semantic="85bfac8371c168f5589b03d487e9ceeb3384f04d384ce555c5f0c52012417719" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 關閉 (`0`)
- **范围:** 關閉 (`0`) ~ 啟用（TURZX） (`1`)
- **步长:** `1`
- **选项:** `0` 關閉, `1` 啟用（TURZX）
- **菜单:** 顯示 \> 外接 HUD \> C4 直連 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
