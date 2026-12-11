<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 開啟雷達軌跡 (0)

**菜单:** 車輛與硬體 \> 雷達

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 開啟雷達軌跡 (0)

`EnableRadarTracks`

-2: VOACC 純視覺測試 -1: 無視覺匹配始終使用 SCC；無 SCC 時使用視覺 0: 始終使用 SCC 縱向距離和相對速度；無 SCC 時使用視覺 1: 僅前雷達與視覺匹配；失敗時使用視覺 2: 前雷達 + 低速 SCC 與視覺匹配；失敗時使用視覺 3: 前雷達視覺匹配失敗後始終使用 SCC；無 SCC 時使用視覺 新視覺目標要求 prob \>= 0.40；所有 SCC 匹配均忽略橫向位置 自動支援傳統 Mando 32/64 槽位版本

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="2d823a506962853edfea4d5d48ec02a839c8d193a878fe9b19243be78f7e3e50" semantic="9b328314c60bb81a0ff43a05b5605c4a01757a51774cda3f9a6b3e76dd51bc80" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** `0`
- **范围:** `-2` ~ `3`
- **步长:** `1`
- **菜单:** 車輛與硬體 \> 雷達
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->
