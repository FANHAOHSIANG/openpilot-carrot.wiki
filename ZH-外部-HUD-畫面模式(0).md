<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 外部 HUD 畫面模式(0)

**菜单:** 顯示 \> 外接 HUD \> 畫面·攝影機

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## 外部 HUD 畫面模式(0)

`ClusterHudScreenMode`

-1: 3D 全螢幕 0: 預設(導航/駕駛報告) 1: 除錯 2: 除錯(系統) 3: 除錯(圖表1) 4: 除錯(圖表2) 5: 駕駛報告 6: 外接導航全螢幕 7: 駕駛畫面 + 右側Nav地圖 Onroad 狀態下，P 檔優先顯示停車畫面，R 檔顯示基於 EV6 尺寸的倒車參考圖。其他檔位或非行車狀態 恢復原畫面模式。

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="600eeed35e04e8e3ba3824b8f079db33d07a2ba7f3e62355307624e9865809d4" semantic="b1ee76145282c420d36e484ff34b32b8727f1f448192cab7d9a4c3a570179536" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** `0`
- **范围:** `-1` ~ `7`
- **步长:** `1`
- **菜单:** 顯示 \> 外接 HUD \> 畫面·攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
