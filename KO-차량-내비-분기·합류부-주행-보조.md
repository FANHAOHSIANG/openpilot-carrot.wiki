<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 분기·합류부 주행 보조

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 차량 내비 분기·합류부 주행 보조

`VehicleNaviJunctionAssist`

외부 내비가 연결되지 않고 순정 내비가 확인한 분기·합류 지점이 300m 이내일 때, 36km/h를 넘으면 최대 가속을 0.8m/s²로 제한합니다. 가속 페달을 밟으면 해제합니다. 차로변경이나 자동 추월 기능은 추가하지 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="1f4d9358c1e0a6b7f969ae0cd9d8b9755c7433fef331341f58ca23879fd48b38" semantic="481ee29cf92add5826f00b1e589572aa791f0e6b53921ef2714f2650386182f6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->
