<!-- CARROT:GENERATED schema="1" locale="ko" group="TESLA_FEATURES" param="TeslaModelPathSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 모델 경로 램프

**메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능

---

<!-- CARROT:SETTING:BEGIN TeslaModelPathSignals -->
<a id="TeslaModelPathSignals"></a>

## Tesla 모델 경로 램프

`TeslaModelPathSignals`

Tesla 자동 방향지시등·데이터 공유가 필요합니다. 횡제어 활성·30km/h 이상에서 차선 곡률 대비 모델 경로의 반복된 경계 통과 예측과 ONNX 점선·인접 차로 형상으로 램프만 요청합니다. 의도 예측과 독립적인 기본 꺼짐 옵션입니다. 내비 회전 사전점등·유턴을 추가하지 않습니다. 오점등 가능, 조향 권한 불변. 변경 후 재부팅·폐쇄 시험장 검증 필요.

<!-- CARROT:AUTO:BEGIN TeslaModelPathSignals -->
<!-- CARROT:AUTO:SOURCE facts="af350ca6361040683d249eeaf75f193d8295a585ced96812847769767adbf108" semantic="c4d6a209d0877d979b60e50da37363652938580a68fd6898912e97a6b7063349" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelPathSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelPathSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaModelPathSignals -->

<!-- CARROT:SETTING:END TeslaModelPathSignals -->
