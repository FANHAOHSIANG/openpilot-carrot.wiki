<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="OsmCurveSpeedEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 全臺離線 OSM 彎道預覽

**菜单:** 駕駛控制 \> 速度與減速 \> 彎道與轉彎

---

<!-- CARROT:SETTING:BEGIN OsmCurveSpeedEnabled -->
<a id="OsmCurveSpeedEnabled"></a>

## 全臺離線 OSM 彎道預覽

`OsmCurveSpeedEnabled`

預設開啟。涵蓋臺灣本島、澎湖、金門、馬祖，停車且連上非計量 Wi-Fi 時自動下載。彎速模式 2/3 生效；無導航路線時，確認定位、方向及近端視覺吻合才提前減速。岔路停止延伸，出彎逐步解除上限。不是導航或自動選路。

<!-- CARROT:AUTO:BEGIN OsmCurveSpeedEnabled -->
<!-- CARROT:AUTO:SOURCE facts="a0a9bc862ce652d7699e5c52ae8e0867d0cdd2a742ecd8598480dacc3b8c07fc" semantic="23839be7def34572662066f31949bc4764ee6e3bd7c14873a40d7ef10aabb0a1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 速度與減速 \> 彎道與轉彎
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END OsmCurveSpeedEnabled -->

<!-- CARROT:MANUAL:BEGIN OsmCurveSpeedEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END OsmCurveSpeedEnabled -->

<!-- CARROT:SETTING:END OsmCurveSpeedEnabled -->
