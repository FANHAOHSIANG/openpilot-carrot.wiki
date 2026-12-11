<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 導航減速效率 0.01m/s^2x(120)

**菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## 導航減速效率 0.01m/s^2x(120)

`AutoNaviSpeedDecelRate`

直接用於計算接近攝像頭和減速帶時的減速曲線。原車及外部導航均不額外增加固定兩秒提前量，也不將此值縮減為80%。存儲值乘以 0.01 m/s²，120 表示 1.2 m/s²。數值越低，開始減速的距離越遠；數值越高，開始減速的距離越近。軟件更新不會更改已保存的設置。

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="fbcd40d14595806c8b21c635595d74a41157dfc79a265b87ed2e076e2ce62c0d" semantic="99aac010ec6902bcab0266c9563f644a3bc92450d4bc3b755aa616b79eda0a95" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `120`
- **范围:** `50` ~ `300`
- **步长:** `10`
- **菜单:** 駕駛控制 \> 速度與減速 \> 測速攝影機
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedDecelRate -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedDecelRate -->

<!-- CARROT:SETTING:END AutoNaviSpeedDecelRate -->
