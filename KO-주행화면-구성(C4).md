<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 주행화면 구성(C4)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## 주행화면 구성(C4)

`ShowModelView`

C4 주행화면에서 카메라 영상과 차선·주행 경로 그림을 선택합니다. 차선·경로에는 앞차 표시도 포함됩니다. 밝기 설정과 관계없이 적용되며, 주행 중 변경하면 약 5초 안에 반영됩니다. 둘 다 숨겨도 속도와 경고는 계속 표시됩니다. 외부 HUD 연결 시에는 ‘외부 HUD 연결 시 본체 카메라’ 설정이 우선합니다.

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="13246c095ca85e3cf12a2c2c2e3a784c1ace33a5ff88a3f1668d6c8dbc5dfcd1" semantic="6320f2a4fa0a2f8d69c2c9186d94f027a635a2520657642be0ffd118de506d54" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 0 카메라 + 차선·경로 (`0`)
- **범위:** 0 카메라 + 차선·경로 (`0`) ~ 3 둘 다 숨김 (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 0 카메라 + 차선·경로, `1` 1 카메라만, `2` 2 차선·경로만, `3` 3 둘 다 숨김
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
