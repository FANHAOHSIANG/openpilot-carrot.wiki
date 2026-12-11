<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="LeadBrakeLights" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前車制動燈觀察（試驗）

**菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈

---

<!-- CARROT:SETTING:BEGIN LeadBrakeLights -->
<a id="LeadBrakeLights"></a>

## 前車制動燈觀察（試驗）

`LeadBrakeLights`

預設關閉。開啟後僅在訊號輔助模式1/2中顯示並記錄前車中央制動燈候選，不參與減速或起步控制。未檢測到不代表燈已關閉。模式0關閉所有輔助處理。

<!-- CARROT:AUTO:BEGIN LeadBrakeLights -->
<!-- CARROT:AUTO:SOURCE facts="2d0528980d893b610c0d30f3ae2026467d7b64773fb43765c09b36489b0bbebb" semantic="970e5c71fd9dc6bae5dc062af3d766fd28a16ffaba663a422916a58129d6b76d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 駕駛控制 \> 速度與減速 \> 訊號燈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadBrakeLights -->

<!-- CARROT:MANUAL:BEGIN LeadBrakeLights -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadBrakeLights -->

<!-- CARROT:SETTING:END LeadBrakeLights -->
