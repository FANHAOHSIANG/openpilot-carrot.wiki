<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 감속 시 차간 여유(0%)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## 감속 시 차간 여유(0%)

`TFollowDecelBoost`

감속 강도에 따라 기준 목표 간격에 추가 여유를 한 번만 더합니다. 감속이 지속되어도 같은 보정이 반복 누적되지 않습니다. 값이 클수록 여유가 커지고, 감속이 약해지면 추가 여유를 서서히 줄입니다. 0%는 추가 여유를 끄며 이미 적용된 여유는 서서히 해제됩니다. 감속 중 기준 차간 축소 보류는 유지합니다.

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="859d849c8f1a1f401ed53d34c38296d1bd52f444453bc66d9a40d37506d56983" semantic="2ffd0192b0884ef416c8c6e88d19af091b4a4e3dcc73bdb3d3f386597116699b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0%`
- **범위:** `0%` ~ `100%`
- **변경 단위:** `10`
- **표시 단위:** `%`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
