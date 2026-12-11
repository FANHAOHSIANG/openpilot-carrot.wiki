<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_MAC" param="ClusterMacHudWarpOffAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 효과 종료 가속도

**메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudWarpOffAccel -->
<a id="ClusterMacHudWarpOffAccel"></a>

## Mac 효과 종료 가속도

`ClusterMacHudWarpOffAccel`

이 값 미만이면 페이드아웃합니다. 기본 1.2 m/s², 최소 0.1이며 시작값보다 최소 0.1 낮아야 합니다. 시작값을 낮추기 전에 종료값부터 낮추세요. 경고·제동·데이터 무효 시 즉시 중지합니다.

<!-- CARROT:AUTO:BEGIN ClusterMacHudWarpOffAccel -->
<!-- CARROT:AUTO:SOURCE facts="5497c6adcb9db6ff9614c6c3cb01699de45ec40b1ea854398b0136fa556966a3" semantic="159c1cbf768b9ec0ab9d93066b5c16a90b8b0b1fab70024aefe933b24c77650b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 1.2 m/s² (`12`)
- **범위:** 0.1 m/s² (`1`) ~ 3.9 m/s² (`39`)
- **변경 단위:** `1`
- **선택지:** `1` 0.1 m/s², `2` 0.2 m/s², `3` 0.3 m/s², `4` 0.4 m/s², `5` 0.5 m/s², `6` 0.6 m/s², `7` 0.7 m/s², `8` 0.8 m/s², `9` 0.9 m/s², `10` 1.0 m/s², `11` 1.1 m/s², `12` 1.2 m/s², `13` 1.3 m/s², `14` 1.4 m/s², `15` 1.5 m/s², `16` 1.6 m/s², `17` 1.7 m/s², `18` 1.8 m/s², `19` 1.9 m/s², `20` 2.0 m/s², `21` 2.1 m/s², `22` 2.2 m/s², `23` 2.3 m/s², `24` 2.4 m/s², `25` 2.5 m/s², `26` 2.6 m/s², `27` 2.7 m/s², `28` 2.8 m/s², `29` 2.9 m/s², `30` 3.0 m/s², `31` 3.1 m/s², `32` 3.2 m/s², `33` 3.3 m/s², `34` 3.4 m/s², `35` 3.5 m/s², `36` 3.6 m/s², `37` 3.7 m/s², `38` 3.8 m/s², `39` 3.9 m/s²
- **메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudWarpOffAccel -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudWarpOffAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudWarpOffAccel -->

<!-- CARROT:SETTING:END ClusterMacHudWarpOffAccel -->
