<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_ONNX" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX 車道與盲點識別

**菜单:** 駕駛控制 \> 轉向 \> ONNX 車道與盲點

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX 車道與盲點識別

`ShareData`

開啟後在 comma 裝置上識別車道型別。僅在單獨開啟 OnnxBsdEnabled 後執行攝影機 BSD；該開關預設關閉，並在已配置且模型估算寬度至少 2m 的左右區域間輪流檢查。關閉本設定會停止視覺服務並保留車輛原有 BSD。即使已開啟，也會等待 onroad 初始化及模型、CAN、Panda 就緒並穩定 0.5 秒後啟動，無需啟用巡航。Offroad 時停止，下次 onroad 重新等待。

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="e126d569612d8bd8f73b320716d9269e206c91cad2c2b95252484b3be9188ef7" semantic="0b7eb807ac0776e4670383929a91536e5acb0f9b422d7124cbbe042a6561dbf2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 轉向 \> ONNX 車道與盲點
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->
