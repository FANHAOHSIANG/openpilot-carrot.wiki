<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_C4_DIRECT" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# C4 직접 USB HUD

**메뉴:** 화면 표시 \> 외부 HUD \> C4 직접 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## C4 직접 USB HUD

`ClusterHud`

0: 끄기 1: TURZX 9.2인치 본체 USB에 연결한 HUD에 적용됩니다. Jetson USB에 연결한 HUD는 이 설정과 무관하게 자동 실행됩니다. 시동 OFF 시 화면을 끄며, 항상 켜기는 HUD 디버그 설정을 따릅니다. Jetson은 지원 런타임에서 추론 중 USB로 HUD·지도·신호등 정보를 받습니다. 구형 수신기는 업데이트 전까지 기존 Wi-Fi 경로를 사용합니다. 본체 출력은 10 FPS, eGPU 활성 시 5 FPS이며 Jetson 목표 출력은 10 FPS입니다.

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="7b1cf6d72ca63f288665ec3c8709aa2d3e93e744326933440173782e33c86def" semantic="85bfac8371c168f5589b03d487e9ceeb3384f04d384ce555c5f0c52012417719" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 끄기 (`0`)
- **범위:** 끄기 (`0`) ~ 켜기 (TURZX) (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 끄기, `1` 켜기 (TURZX)
- **메뉴:** 화면 표시 \> 외부 HUD \> C4 직접 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
