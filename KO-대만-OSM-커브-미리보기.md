<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="OsmCurveSpeedEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 대만 OSM 커브 미리보기

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN OsmCurveSpeedEnabled -->
<a id="OsmCurveSpeedEnabled"></a>

## 대만 OSM 커브 미리보기

`OsmCurveSpeedEnabled`

경로가 없을 때 대만 본섬·펑후·진먼·마쭈의 오프라인 도로를 사용합니다. 기본 켜짐. 주차 중 Wi-Fi에서 자동 다운로드하며 턴속도 모드 2/3에서 동작합니다. 갈림길에서는 미리보기를 중단하고 위치·방향·비전 일치 후에만 속도 상한을 적용합니다.

<!-- CARROT:AUTO:BEGIN OsmCurveSpeedEnabled -->
<!-- CARROT:AUTO:SOURCE facts="75c37f12e32bc8260fc4b2b92db8375477880213107bc0c1d42d325061720485" semantic="23839be7def34572662066f31949bc4764ee6e3bd7c14873a40d7ef10aabb0a1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END OsmCurveSpeedEnabled -->

<!-- CARROT:MANUAL:BEGIN OsmCurveSpeedEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END OsmCurveSpeedEnabled -->

<!-- CARROT:SETTING:END OsmCurveSpeedEnabled -->
