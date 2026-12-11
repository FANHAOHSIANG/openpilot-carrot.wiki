<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="AutoNaviSpeedCtrlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 네비게이션감속모드(2)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedCtrlMode -->
<a id="AutoNaviSpeedCtrlMode"></a>

## 네비게이션감속모드(2)

`AutoNaviSpeedCtrlMode`

0: 감속안함 1: 과속카메라 2: 과속카메라+과속방지턱 3: 과속카메라+과속방지턱+이동식카메라 순정 내비 CAN(VehicleNaviCanControl)의 이동식 단속 구간(내비 파란 원)도 이 값을 따릅니다. 3이면 감속하고, 2 이하이면 이동식 구간 경고를 무시합니다. 같은 경고에 고정식·신호·후면 카메라가 함께 있으면 항상 감속합니다.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedCtrlMode -->
<!-- CARROT:AUTO:SOURCE facts="0408a085e9ad1bc581bf4694ff3afd2d63ebc18b92df83e06c1c8a4024daba65" semantic="44b8c8548aa504aacebc7254312cdffcfb364e955ea7ac58da7ac06b025fef0a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `2`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedCtrlMode -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedCtrlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedCtrlMode -->

<!-- CARROT:SETTING:END AutoNaviSpeedCtrlMode -->
