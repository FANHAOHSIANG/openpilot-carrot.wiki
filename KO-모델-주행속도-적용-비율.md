<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="ApplyModelSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 모델 주행속도 적용 비율

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN ApplyModelSpeed -->
<a id="ApplyModelSpeed"></a>

## 모델 주행속도 적용 비율

`ApplyModelSpeed`

이 테스트 브랜치에서 자동 모델 속도는 수동 설정속도를 넘지 않습니다. 음수는 더 낮은 모델 목표를 적용하며 양수 자동 증가는 차단됩니다.

<!-- CARROT:AUTO:BEGIN ApplyModelSpeed -->
<!-- CARROT:AUTO:SOURCE facts="c221d3fd84b50fe076ea17a7cb79211b0c4306d40ca57d30a7170e2206b3bb67" semantic="184fb8a8884ea5ca12980472f46a7790184c704da96f5a83a7e4952690a1627a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0%`
- **범위:** `-120%` ~ `120%`
- **변경 단위:** `1`
- **표시 단위:** `%`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ApplyModelSpeed -->

<!-- CARROT:MANUAL:BEGIN ApplyModelSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ApplyModelSpeed -->

<!-- CARROT:SETTING:END ApplyModelSpeed -->
