<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="SteerActuatorDelay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# SteerActuatorDelay(30)

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN SteerActuatorDelay -->
<a id="SteerActuatorDelay"></a>

## SteerActuatorDelay(30)

`SteerActuatorDelay`

조향 반응 지연 보상: 30=0.30초, 0=자동 학습(LiveDelay). 높을수록 미리 조향합니다. 커브 진입은 무게중심 비율의 영향도 받습니다. 비교할 때 SAD·SR은 유지하세요.

<!-- CARROT:AUTO:BEGIN SteerActuatorDelay -->
<!-- CARROT:AUTO:SOURCE facts="b74aa90fbb07afdf9e410abe242df35d790753fbb046d50cd03d7d1c0e642e70" semantic="e239419970c806e82e9dd70cd39122b6058da6bbc680d8ea1d7bce3f665abcd7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `30`
- **범위:** `0` ~ `300`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 조향감
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerActuatorDelay -->

<!-- CARROT:MANUAL:BEGIN SteerActuatorDelay -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerActuatorDelay -->

<!-- CARROT:SETTING:END SteerActuatorDelay -->
