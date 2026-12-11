<!-- CARROT:GENERATED schema="1" locale="ko" group="TESLA_FEATURES" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 자동 방향지시등

**메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## Tesla 자동 방향지시등

`TeslaAutoTurnSignals`

차량 CAN과 실제 스토크가 있는 Model 3/Y: 회전 desire 시작 시 점등, 실측 방위·핸들 복귀로 완료. 확인된 회전만 신선한 허용 아래 정차 유지하며 차로변경 준비 점등은 유지합니다. 운전자 우선, 조향·출발 권한은 그대로입니다. 기본 꺼짐, 변경 후 재부팅 필요. 실차 검증 전 일반 도로에서 사용하지 마세요.

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="f6c285025d564333d96efab6ad385f747cdbf90ac5325eddd090594644f66233" semantic="e4e1dbd7708a0a0323e9a45eef9d3e8aa4f90aed18b960b4b06c5a84fdb5603d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->
