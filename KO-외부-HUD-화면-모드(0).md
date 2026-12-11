<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 화면 모드(0)

**메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## 외부 HUD 화면 모드(0)

`ClusterHudScreenMode`

-1: 3D 전체화면 0: 기본(내비/주행 리포트) 1: 디버그 2: 디버그(시스템) 3: 디버그(그래프1) 4: 디버그(그래프2) 5: 주행 리포트 6: 외부 내비 전체화면 7: 주행화면 + 오른쪽 Nav 지도 Onroad P에서는 주차 화면, R에서는 EV6 제원의 후진 참고 화면을 우선 표시합니다. 다른 기어 또는 offroad에서는 기존 화면 모드로 돌아갑니다.

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="8b6f89a1f82f245e490383dac0bfec0091301da728825694781e01cb5e03ca46" semantic="b1ee76145282c420d36e484ff34b32b8727f1f448192cab7d9a4c3a570179536" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `-1` ~ `7`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
