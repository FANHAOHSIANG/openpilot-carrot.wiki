<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 轉向燈輸出

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 輸出裝置

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 轉向燈輸出

`CanfdBlinkerKick`

通過Panda使用車輛SPAS報文發送共用轉向燈請求。默認關閉。支持ECAN上確認SPAS 0x165（24字節）、0x16A（32字節）及撥杆0x3C1或0x417（均為8字節）的攝像頭SCC CAN-FD配置，不按車型名稱限制。 自動點亮使用自動轉向燈、手動變道轉向燈、手動轉彎轉向燈及模型觀察設置，與USB2CAN和BT2CAN共用啟動、保持和結束判斷。自動轉向燈0關閉自動請求，保留藍牙按鈕的單次請求。 開啟在下次OnRoad啟動生效，關閉立即生效，需要更新後的Panda固件。開啟會停止USB2CAN和BT2CAN輸出，等待舊請求到期及獨佔輸出權，。舊SPAS輸出及駐車試驗已刪除。僅選擇舊輸出時，不會自動切換至新輸出或USB2CAN/BT2CAN。在支持的車輛上手動開啟此輸出並重啟後清除舊選擇。 真實撥杆優先並終止自動輸出。自動燈光反饋與轉向請求隔離。共用請求結束後停止SPAS輸出並恢復ECU默認會話，剩餘閃爍時間取決於車輛。 保留已有輸出和共用設置值。舊模型變道閃爍次數設置已移除，請使用共用設置。 手動變道和轉彎正常提前完成時，Panda/SPAS從首次發送請求起至少保持2秒。實際撥杆操作、取消、輸入或車道錯誤會立即結束請求。實際閃爍次數取決於車輛。 每次新請求前需確認10幀CRC正確且計數器連續的原車SPAS報文及新鮮中立撥杆；ECU暫停通信時仍需持續接收撥杆。僅CAN地址相同不代表兼容。 有效的藍牙轉向燈按鈕單次請求，在同方向實際燈光點亮後進入原有變道判斷。需車速至少30km/h、橫向控制激活，並滿足原有車道、盲區及轉向確認條件。模型觀察或手動轉彎自動點燈不會變成變道請求；請求結束或遙控器斷開後的剩餘閃爍不會觸發新的變道。 Panda/SPAS的藍牙單次請求在正常輸入下確認實際燈光亮滅3次後結束。由該請求啟動的同方向變道從開始到收尾持續點燈，提前完成仍補足3次閃爍。撥杆操作、輸入錯誤及遙控器斷開優先；變道中橫向控制解除、取消或反向轉向會立即停止。燈光反饋缺失或固定時限4秒，變道狀態持續時最長15秒。延長點燈不會產生新的變道請求。 Panda/SPAS也支持在嘉華日誌中確認的ECAN 0x417（8字節）撥杆輸入。啟動時選擇一種已檢測到的協議，兩者同時存在時優先0x3C1。所選輸入必須校驗正確、接收及時且先確認中立狀態，不把0x413燈光狀態當作駕駛員輸入。更新後需重啟，實際點燈需在車輛上確認。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="7a480caf53660ba96c955c1e7885b751c3c00a85b618a09291d19243cf6e83b0" semantic="d148bd2680cf82b237086b19280e6f9cf45d5e163b5db4effbd7b688133529c5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 輸出裝置
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
