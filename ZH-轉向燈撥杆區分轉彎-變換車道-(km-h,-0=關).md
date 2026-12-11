<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 轉向燈撥杆區分轉彎/變換車道 (km/h, 0=關)

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 撥杆操作

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## 轉向燈撥杆區分轉彎/變換車道 (km/h, 0=關)

`BlinkerLatchedTurn`

僅限現代 CAN-FD（0x3C1 撥杆訊號）。0 為關閉。設定速度及以下時，先半撥（單觸），轉向燈亮-滅-亮之後再撥到底（鎖定）為左/右轉彎；直接鎖定或僅單觸為變換車道；撥杆仍在單觸位置時不開始變換車道（鎖定前也會經過該位置約 0.1 秒）。超過設定速度時，即使鎖定撥杆也只變換車道。

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="14e011d364db6c61e32be914a706e00f50045664672f57a7d1691b8cff6fb6ee" semantic="566b470d492bb21679ac3a9f89bf1e61c62cad071008ec3b1f8eb3e8121a90ba" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h`
- **范围:** `0km/h` ~ `80km/h`
- **步长:** `5`
- **显示单位:** `km/h`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 撥杆操作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->
