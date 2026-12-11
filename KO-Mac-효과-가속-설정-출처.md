<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_MAC" param="ClusterMacHudWarpThresholdSource" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 효과 가속 설정 출처

**메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpThresholdSource -->
<a id="ClusterMacHudWarpThresholdSource"></a>

## Mac 효과 가속 설정 출처

`ClusterMacHudWarpThresholdSource`

0은 Mac 로컬 임계값 3개, 1은 아래 Web 값을 사용합니다. 효과를 자동 활성화하지 않습니다. 두 스타일은 공통 임계값을 사용하며 차량 가속 제어는 변경하지 않습니다. 정차 중 변경하고 완전한 유효 스냅샷에서 적용됩니다.

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:AUTO:SOURCE facts="84176f979b2cde7c050ac4ab66299f33bcf0dbb3b925d84ee44484c35dd9a9f3" semantic="09f845640193931b98a86450e35f6fa03128a12a39f4b4ec8e4ffa749e3df869" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** Mac 로컬 임계값 (`0`)
- **범위:** Mac 로컬 임계값 (`0`) ~ Carrot Web 임계값 사용 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` Mac 로컬 임계값, `1` Carrot Web 임계값 사용
- **메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpThresholdSource -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpThresholdSource -->

<!-- CARROT:SETTING:END ClusterMacHudWarpThresholdSource -->
