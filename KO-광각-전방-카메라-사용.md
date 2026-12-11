<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_CAMERA" param="UseWideCamera" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 광각 전방 카메라 사용

**메뉴:** 시스템 \> 카메라

---

<!-- CARROT:SETTING:BEGIN UseWideCamera -->
<a id="UseWideCamera"></a>

## 광각 전방 카메라 사용

`UseWideCamera`

기본값은 켜짐입니다. 광각 전방 카메라가 고장 난 장치에서만 끄세요. 끄면 camerad가 광각 카메라를 동기화 대상에서 제외하고 modeld가 일반 전방 카메라 영상을 두 입력에 재사용합니다. 카메라 화각과 모델 성능이 달라질 수 있습니다. 변경 후 기기를 재부팅하세요.

<!-- CARROT:AUTO:BEGIN UseWideCamera -->
<!-- CARROT:AUTO:SOURCE facts="57330342d9b495763341562c06db09468a0c745c2265219ae6c6ce35d3c31311" semantic="07421f7123de8015a0e1a993720319fe18eaa0e77fb1d6a094b0530d7206891c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 시스템 \> 카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseWideCamera -->

<!-- CARROT:MANUAL:BEGIN UseWideCamera -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END UseWideCamera -->

<!-- CARROT:SETTING:END UseWideCamera -->
