<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelBump" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 감속 중지: 과속방지턱

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelBump -->
<a id="VehicleNaviDecelCancelBump"></a>

## 감속 중지: 과속방지턱

`VehicleNaviDecelCancelBump`

감속 중지 요청이 켜져 있을 때, 순정 내비 과속방지턱 감속을 + 버튼·악셀톡으로 중지할 수 있게 합니다. 방지턱 감속 목표(AutoNaviSpeedBumpSpeed·AutoNaviSpeedBumpTime·AutoNaviSpeedDecelRate로 계산)가 설정 속도보다 낮아 실제로 감속 중일 때만 입력을 씁니다. 중지는 가장 가까운 방지턱 하나에만 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelBump -->
<!-- CARROT:AUTO:SOURCE facts="2e48dd535f723dab9deac8ac3b0fbdd0c25bab321858aa06de14c09f37054724" semantic="2a7b4e7d063b6859e6cb32e3c24836b537059edf6a9fdca651c90986e86fa83b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelBump -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelBump -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelBump -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelBump -->
