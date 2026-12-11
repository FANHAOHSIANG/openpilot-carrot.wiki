<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 드라이브모드:(3)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 드라이브모드:(3)

`MyDrivingMode`

1: 에코 - 최대 가속도 ×0.9, 시간 차간 ×1.1, 앞차 반응 최대 2. 2: 안전 - 최대 가속도 ×0.8, 시간 차간 ×1.2, 앞차 반응 최대 3. 멀리서부터 천천히 감속하도록 제동 여유를 둡니다. 3: 일반 - 기본 가속·차간과 선택한 앞차 반응을 사용합니다. 4: 고속 - 최대 가속도 ×1.2, 선택한 앞차 반응 유지. 신호등 자동 정지는 사용하지 않습니다. 모드별 별도 저크 보정은 없으며 모드 차간 여유는 복귀 때 서서히 줄어듭니다. 낮은 반응 설정과 0은 올리지 않습니다.

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="dc4216d394cce334a3fad3756eaf81ffdc5af011f5c99eb14f508093493e78ca" semantic="bef42a95d451c45796dc99d84972877f94aa98c2e2ea19b76f251dc88a41b263" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `3`
- **범위:** `1` ~ `4`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->
