<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 傳送方式

**菜单:** 車輛與硬體 \> 轉向燈控制 \> 輸出裝置

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS 傳送方式

`CanfdBlinkerKickMode`

「Panda/SPAS 轉向燈輸出」傳送轉向燈指令的方式。預設1。 0: 僅在泊車ECU應答暫停請求且原廠SPAS幀停止後傳送; 無應答則不點亮(IONIQ 5 PE 未應答)。 1: 搭載。ECU無應答時, panda把我們的SPAS幀緊跟在原廠SPAS幀之後傳送, 同一ID不會同時起始, 避免衝突。ECU應答時與0相同。 - 適用車型與接線與「Panda/SPAS 轉向燈輸出」相同。 模式1確認ECU無應答後，只要原廠SPAS接收與輸出所有權持續正常，可從確認時刻起60秒內複用該結果，避免下一請求再次等待0.4秒。接收中斷、新ECU應答、所有權丟失、設定變化或到期後重新確認。模式0仍須ECU應答，原廠幀同步與駕駛員取消條件不變。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="0b6f96a72e32c367de1ee800c1cd88304822cd599e37c43a1b2960af5dd49a46" semantic="9b59112709a4d839c959694c82e4af4e480a29b7bd7313c8f67cc0d0f7031b6c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 允許搭載發送 (`1`)
- **范围:** 必須有ECU應答 (`0`) ~ 允許搭載發送 (`1`)
- **步长:** `1`
- **选项:** `0` 必須有ECU應答, `1` 允許搭載發送
- **菜单:** 車輛與硬體 \> 轉向燈控制 \> 輸出裝置
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->
