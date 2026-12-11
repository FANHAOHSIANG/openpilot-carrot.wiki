<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 동작 모드

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMode -->
<a id="VehicleNaviAtcMode"></a>

## ATC 동작 모드

`VehicleNaviAtcMode`

0:사용안함 1:차선변경·턴 2:차선변경·턴+속도 3:속도 우회전 전 자동 차선변경 거리는 세부 설정에서 조정합니다. 0m는 끄기입니다. 추가 기능은 1·2번에서만 작동합니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:AUTO:SOURCE facts="5b58ba9c00187a6cac75c77aa45d8f43f34a9759901078dbb9a3446dc77bff17" semantic="687433501699908f248a517282290e236914494d261b13c6f7f81fd429164472" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMode -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMode -->

<!-- CARROT:SETTING:END VehicleNaviAtcMode -->
