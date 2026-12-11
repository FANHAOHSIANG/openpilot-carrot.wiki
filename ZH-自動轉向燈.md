<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自動轉向燈

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 自動轉向燈

`AutoBlinkerControl`

0：關閉（保留藍牙輕觸）。1：低於5km/h藍牙保持至轉彎結束，從ATC audioTurn提示開始保持，路口停車時不熄滅，實際轉彎後方向盤回正時解除。2：另含實際開始的ATC變道，等待時不亮。同方向取消保持，反方向切換。原車撥杆優先。需要支持的Jetson USB-CAN/B1車輛。 ATC在確認發送完成但未亮燈時最多重試一次。有效TBT座標與車輛GPS確認直行通過後自動取消；位置不可靠時不使用該位置取消判斷。 TBT按audioTurn距離及行駛距離跟蹤至轉彎點後30米。確認對應方向轉角超過30度且車身方向變化至少20度後，車速至少1km/h時方向盤回到±20度以內立即結束保持。進入轉彎前的信號燈停車仍保持。新的下一轉彎提示在當前轉彎結束後接續；對應方向轉角達到30度後，駕駛員反向施力使轉角越過零點進入反方向時取消。已確認發送及亮燈的TBT保持不因接收端driver\_override狀態單獨解除。不能保證原車燈立即熄滅。 按巡航 CANCEL 會停止自動轉向燈請求並解除自動保持。泊車轉動方向盤不會重新觸發；用 SET/RES 或 +/− 解除巡航取消狀態後，新動作才可觸發。原車撥杆和藍牙轉向燈按鈕仍可手動使用。 支持的Panda/SPAS輸出使用相同設置和判斷，適用於ECAN上確認SPAS 0x165（24字節）、0x16A（32字節）及撥杆0x3C1（8字節）的攝像頭SCC CAN-FD配置，不按車型名稱限制。 USB2CAN/BT2CAN已確認的TBT保持沿用接收器driver\_override處理。Panda/SPAS確認真實撥杆操作後結束TBT保持。

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="7d450f2f056c5803215a544070303d1bc38e2aeb0095deb97ae88bd58a09ec52" semantic="579e6c56b3fb6088ffabdbbae63df14ae69d665252b7cf7f2a327f19714fcbb5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 自動點亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->
