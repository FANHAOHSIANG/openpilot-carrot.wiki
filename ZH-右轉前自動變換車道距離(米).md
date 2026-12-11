<!-- CARROT:GENERATED schema="1" locale="zh" group="ATC_GENERAL" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 右轉前自動變換車道距離(米)

**菜单:** ATC · 自動轉向 \> 通用 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## 右轉前自動變換車道距離(米)

`AutoTurnControlRightLaneChange`

0米關閉，最大可設定2000米。最新導航明確確認為高速公路或汽車專用道路時使用設定距離；普通道路、道路型別未知或資訊過期時使用設定值與500米中的較小值。設為2000米時，普通道路500米、高速公路2000米。不會僅憑車道數量判斷高速公路。保留原有設定值。原開啟設定在啟動時轉換為250米。附加於ATC模式1或2。車速至少10km/h時，距TBT右轉或右側分岔設定距離以內且尚未開始轉彎時請求右轉向燈。需要protocol-matched USB2CAN, BLE or Panda/SPAS、AutoBlinkerControl=2及LaneChangeNeedTorque=0。後方僅檢查有效原車BSD警告，不使用角雷達距離。右側目標車道的前方車輛當前距離及按相對速度預測3秒後的距離均須至少5米。前雷達故障或資料過期時不啟動。請求前轉向會重新確認條件，請求後駕駛員干預會取消。 低於30km/h開始的訊號始終僅作顯示；至少30km/h開始時才進入既有變換車道流程。右側車道線到道路邊緣須至少2.5米。 原生Kick也將至少30km/h啟動且透過條件檢查的ATC請求的實際燈光反饋交給既有變換車道判斷。僅顯示的訊號和取消後的剩餘閃爍仍不觸發自動轉向。保留4秒開始等待和原有取消條件，不保證最少閃爍次數。

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="2f64fa73a48af86d6266d113f4cc900c7c6859f8c3d941c77bd9d39588225c34" semantic="eeca7305ede96081493524ff3f7c55c029383869b8149674eafd408968b67098" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0m`
- **范围:** `0m` ~ `2000m`
- **步长:** `50`
- **显示单位:** `m`
- **菜单:** ATC · 自動轉向 \> 通用 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
