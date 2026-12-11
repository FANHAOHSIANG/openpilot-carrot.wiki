<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_AUX" param="SpeedFromPCM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 來自 PCM 的速度 (原廠 SCC)

**菜单:** 車輛與硬體 \> 車輛輔助

---

<!-- CARROT:SETTING:BEGIN SpeedFromPCM -->
<a id="SpeedFromPCM"></a>

## 來自 PCM 的速度 (原廠 SCC)

`SpeedFromPCM`

PCM 車輛速度控制。0: 彎道/攝影機減速 + 縱向控制，1: 使用原廠設定速度且不連續傳送按鈕，2: 彎道/攝影機減速，3: 本田/豐田（豐田/雷克薩斯使用原廠設定速度，不切換縱向控制模式）

<!-- CARROT:AUTO:BEGIN SpeedFromPCM -->
<!-- CARROT:AUTO:SOURCE facts="b97e615774771814a88417f786f4eee9d749ae13b03be81841b90ab6c0f1466b" semantic="7d8a9b7b90caf9f87b2b0dee0d628fca08bbf5351df45f62f22460e8a88c2f6d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `2`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 車輛與硬體 \> 車輛輔助
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SpeedFromPCM -->

<!-- CARROT:MANUAL:BEGIN SpeedFromPCM -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SpeedFromPCM -->

<!-- CARROT:SETTING:END SpeedFromPCM -->
