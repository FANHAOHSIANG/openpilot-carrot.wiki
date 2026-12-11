<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CAMERA" param="VehicleNaviSectionAvgControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 구간단속 평균속도 제어

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSectionAvgControl -->
<a id="VehicleNaviSectionAvgControl"></a>

## 차량 내비 구간단속 평균속도 제어

`VehicleNaviSectionAvgControl`

외부 내비가 연결되지 않았을 때만 적용합니다. 구간 제한속도에 안전계수를 곱한 값을 목표 평균속도로 사용합니다. 정체 등으로 목표보다 느리게 달려 여유 시간이 생기면 크루즈 설정 속도까지 자동으로 허용합니다. 여유 시간이 줄면 구간 상한으로 돌아가며, 구간 종료 시 계산을 초기화합니다. 크루즈 버튼과 가속페달은 기존대로 작동합니다. 시작·중간·종점 카메라 앞에서는 지점 감속도 적용합니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:AUTO:SOURCE facts="c0a4d9e6aec38133ab1560a335b1e46631fc6feb57b0e408c174a690028058cf" semantic="013e808d6549273efe87c69872bd508c83d8e4e7a392db029d34db45cd507d72" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSectionAvgControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviSectionAvgControl -->

<!-- CARROT:SETTING:END VehicleNaviSectionAvgControl -->
