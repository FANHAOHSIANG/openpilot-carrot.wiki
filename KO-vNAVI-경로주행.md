<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 경로주행

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 경로주행

`VehicleNaviRouteDrive`

호환되는 순정 안내를 ATC와 지도 도로로 구성한 주변 경로에 사용합니다. 기본 꺼짐이며 외부 내비가 우선합니다. 현대·기아 CAN-FD는 유효한 24바이트 TBT를 우선하며, TBT가 없는 차량은 선택된 ADASIS 안내 경로의 뚜렷한 좌·우회전도 사용합니다. 목적지 없는 예상 경로는 제외하고 재탐색·안내 종료·수신 만료 시 후보를 버립니다. 차종명 대신 프로토콜로 판단하며 순정 내비의 전체 경로를 가져오지는 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="bad948ee573f2838b8954fcf00f737c28cb4f8cc3464a627c5c747b6c255bad3" semantic="aa906fb7c1c88e063bce8738c5ea2e0042658ec11bf87e1b9b58a5830ed7c079" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
