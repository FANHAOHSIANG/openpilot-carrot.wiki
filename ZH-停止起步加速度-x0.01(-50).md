<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 停止起步加速度 x0.01(-50)

**菜单:** 駕駛控制 \> 巡航與車距 \> 停車與再起步

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 停止起步加速度 x0.01(-50)

`StoppingAccel`

調整停止控制的加速度進入閾值和減速目標。僅可設定-100至-50；-50代表-0.50m/s²。數值越負，減速目標越強。已有更強的制動請求保持不變，軟保持使用車型的停車保持加速度。修改約一秒內生效，行駛中也適用。 現代/起亞 CANFD 的 openpilot 縱向控制從 StopReq 首幀起將 aReqRaw 和 aReqValue 置零，因此保持 StopReq 時本設定不改變傳送的加速度。已移除自動釋放和重試。

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="81ea663865f8cabc14855d44488650b5a90c3e176fce3764ef100017e3cf3c82" semantic="ec00325e09db0c4e906352626295d52456db49637846bf7772d0e43ba8419075" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-50`
- **范围:** `-100` ~ `-50`
- **步长:** `10`
- **菜单:** 駕駛控制 \> 巡航與車距 \> 停車與再起步
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->
