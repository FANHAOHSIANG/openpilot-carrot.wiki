<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="TrafficStopDistanceAdjust" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 交通訊號停止距離調整

**菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈

---

<!-- CARROT:SETTING:BEGIN TrafficStopDistanceAdjust -->
<a id="TrafficStopDistanceAdjust"></a>

## 交通訊號停止距離調整

`TrafficStopDistanceAdjust`

調整交通號誌的停車位置。若確認停止點正前方有靜止車輛，將自動改以相對該車的間距修正停車位置。

<!-- CARROT:AUTO:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:AUTO:SOURCE facts="6579fe67f5bb14ab190dc74bfe421813fa6959b1209f3753dc6d838efce8f57a" semantic="08341e0fb9d5cd1153e62ca5b8953e028a818b457b5a9b32acbb5445db5d5ed6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-150cm`
- **范围:** `-600cm` ~ `600cm`
- **步长:** `100`
- **显示单位:** `cm`
- **菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TrafficStopDistanceAdjust -->

<!-- CARROT:MANUAL:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TrafficStopDistanceAdjust -->

<!-- CARROT:SETTING:END TrafficStopDistanceAdjust -->
