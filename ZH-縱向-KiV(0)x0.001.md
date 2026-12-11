<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 縱向 KiV(0)x0.001

**菜单:** 駕駛控制 \> 巡航與車距 \> 加減速調校

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## 縱向 KiV(0)x0.001

`LongTuningKiV`

縱向控制積分增益。現代、起亞和捷尼賽思的一般縱向控制固定為 Ki 0，因此不會顯示或應用此設定。 豐田/雷克薩斯的通用 Ki=0 固定，以避免與專用控制器重複補償；此設定隱藏且不應用儲存值。 已識別為 Ray EV Comma Pedal 控制時顯示此設定，並在約一秒內將儲存值應用於速度 PID。 實際 Ki 為儲存值乘以 0.001。

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="1aa546d5688d5a0955024ede87937cb1625493ee4357e718b1f3301b1c0b17e4" semantic="40ad89150926c421937618671f8d49178dc2e73129faa3fe69bce7a806f0144d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0`
- **范围:** `0` ~ `2000`
- **步长:** `1`
- **菜单:** 駕駛控制 \> 巡航與車距 \> 加減速調校
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->
