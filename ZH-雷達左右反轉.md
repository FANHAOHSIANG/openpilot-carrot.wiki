<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="RadarTrackFlip" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 雷達左右反轉

**菜单:** 車輛與硬體 \> 雷達

---

<!-- CARROT:SETTING:BEGIN RadarTrackFlip -->
<a id="RadarTrackFlip"></a>

## 雷達左右反轉

`RadarTrackFlip`

校正前雷達軌跡的左右方向。 0：正常（預設） 1：反轉橫向位置和橫向速度 不適用於 SCC、角雷達或視覺。同時影響前車選擇和雷達顯示。不按車型自動反轉；僅在確認左右不一致後選擇。更改後請重新啟動車輛或裝置。

<!-- CARROT:AUTO:BEGIN RadarTrackFlip -->
<!-- CARROT:AUTO:SOURCE facts="a8a2a5bfa4bf543f50915b8eaed3098f4d6738dd3499bc39e54671fd71315d76" semantic="fe13dd059ab40e9446a95b08f546a34dbeeaa9257dd2b37a10c006b4cd92a561" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 正常 (`0`)
- **范围:** 正常 (`0`) ~ 左右反轉 (`1`)
- **步长:** `1`
- **选项:** `0` 正常, `1` 左右反轉
- **菜单:** 車輛與硬體 \> 雷達
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarTrackFlip -->

<!-- CARROT:MANUAL:BEGIN RadarTrackFlip -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END RadarTrackFlip -->

<!-- CARROT:SETTING:END RadarTrackFlip -->
