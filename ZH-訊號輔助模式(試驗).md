<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 訊號輔助模式（試驗）

**菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 訊號輔助模式（試驗）

`SignalAssistMode`

0:關閉識別、顯示及控制。1:行駛中持續顯示識別結果，提供提醒及停車時紅燈起步限制。2:在1的基礎上增加行駛中減速準備；確認有效紅燈且50米以內沒有前車時逐漸請求約-0.5m/s²。任一跟蹤前車進入50米以內則取消輔助減速，保留原有跟車。停車後與模式1相同，輔助減速不直接要求停車。停車紅燈起步限制僅在5km/h及以下保留，超過該速度後清除此前的停車記憶。夜間需要兩個紅燈及道路方向支援；紅燈證據消失或綠燈衝突時取消準備。顯示與控制介入獨立，舊結果最多暗顯2秒後轉為未知。與主模型獨立，試驗功能仍可能誤檢或漏檢。

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="e9799ac3bf50e36bbced5a8671cf64aeaf5f5128a5ca10bc484fe402d9b3b5c4" semantic="3e36d15191883faca0eac8785a1f28d60e2bf80acf991a42102a37bd03886fb8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->
