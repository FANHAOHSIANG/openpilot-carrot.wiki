<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_MAC" param="ClusterMacHudEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Mac 외부 HUD 활성화

**메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD

---

<!-- CARROT:SETTING:BEGIN ClusterMacHudEnabled -->
<a id="ClusterMacHudEnabled"></a>

## Mac 외부 HUD 활성화

`ClusterMacHudEnabled`

Mac 외부 표시만 켜고 끕니다. JetLink, 추론 및 C4 직접 HUD는 변경하지 않습니다. 기존 시동/디버그 조건을 유지합니다. 정차 중 변경하고 최신 Mac helper를 사용하세요.

<!-- CARROT:AUTO:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:AUTO:SOURCE facts="3f5e2dbdcd04537f2ec561df9d82f70bcd8e2f58482908f0c6c38166ddb3e53c" semantic="693a5ff0ace0de16d7c08bfaf57f7435626af7c263dbc7b512befc3b60cc1e05" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 켜기 (`1`)
- **범위:** 끄기 (`0`) ~ 켜기 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 끄기, `1` 켜기
- **메뉴:** 화면 표시 \> 외부 HUD \> Mac 외부 HUD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterMacHudEnabled -->

<!-- CARROT:MANUAL:BEGIN ClusterMacHudEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterMacHudEnabled -->

<!-- CARROT:SETTING:END ClusterMacHudEnabled -->
