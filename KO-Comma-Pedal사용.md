<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_DEVICE" param="CommaPedalEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Comma Pedal사용

**메뉴:** 차량·하드웨어 \> 기기 하드웨어

---

<!-- CARROT:SETTING:BEGIN CommaPedalEnabled -->
<a id="CommaPedalEnabled"></a>

## Comma Pedal사용

`CommaPedalEnabled`

ACC 미 장착 차량에서 Comma Pedal 장치를 통한 종방향 제어를 허용합니다. CC\_ONLY\_CAR 차량에서만 사용할 수 있으며, 차량의 Cruise ready가 꺼져 있을 때에만 작동합니다. Cruise ready 상태에서는 순정 크루즈 컨트롤이 우선하여 Comma Pedal 제어를 사용할 수 없습니다.

<!-- CARROT:AUTO:BEGIN CommaPedalEnabled -->
<!-- CARROT:AUTO:SOURCE facts="614f1460cf56a7b93bd6ca5d4e2f33fc8eef0bbfc96d413374a8580e9449244f" semantic="524816045365a3a8b20a9cb3d13ad582ac0951ec21a5286cc84007bec5cea707" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 기기 하드웨어
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CommaPedalEnabled -->

<!-- CARROT:MANUAL:BEGIN CommaPedalEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CommaPedalEnabled -->

<!-- CARROT:SETTING:END CommaPedalEnabled -->
