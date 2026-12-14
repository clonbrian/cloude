# Pending builds — verified but not yet submittable

Activities whose numbers are checked but which are missing a required input, so they are
**not** in a `Latest Activity` slot (see "Single-tier pool stock" in `api-rules.md`).
Build each into a slot the moment the missing piece arrives, then delete its entry here.

---

## Waiting on per-prize 張數 (brief of 2026-12-14, reminder set for 2026-12-15 09:30)

`prizeDistribution.prizes` needs each amount's daily ticket count × activity days.
Everything else below is verified: probabilities sum to 100 and each EV matches the
brief's 每張價值 exactly.

### BNGMMKTP12160103 — BNG MMK 單寶箱
- TREASURE_PICK single-tier, 19 days, `2026-12-16 12` → `2027-01-04 12`, redeem `2027-01-05 12`
- platform `BNG`, MMK, grandPrize `500000000`, turnoverPerTicket `300000`,
  maxTicketPerPlayer `100`, presentPrizeNum `9`, adjust ±50
- prizes / probability: 300:32, 500:32, 1000:10, 1500:10, 2000:5, 2500:5, 3000:3, 5000:3, 30000:0 — EV 971
- games `{"BNG":["948","986","1031","864","1066","875","1082","1065"]}`
- banner `…/Banner/11533BNGMM2TR.webp`, background `…/Background/11533BNGMM2TR_BG.webp`
- Burmese copy composed; day list is 19 rows at 10:30

### AWPHPGE12201227 — ACEWIN PHP 金銀銅蛋 + 日勛章
- GOLDEN_EGG, skinName `egg`, 8 days, `2026-12-20 12` → `2026-12-28 12`, redeem `2026-12-29 12`
- platform `ACEWIN`, PHP, grandPrize `5000000`, turnoverPerTicket `2999`,
  maxTicketPerPlayer `50`, presentPrizeNum `3`, adjust ±50
- prizes / probability: 2:20, 5:20, 8:20, 12:15, 20:13, 30:5, 50:5, 100:2, 500:0 — EV 13.4
- `isAllowRankReward` true, `rankRewardSetting` `{"daily":"400,400,400,400,900,900,900,900,2100"}`
- games `{"ACEWIN":["1045","1110","1022","1050","1026","1089","5706","5703"]}`
- banner `…/Banner/11584ACEWINPH3GE.webp`, background `…/Background/11584ACEWINPH3GE_BG.webp`

### KMVNDTP12210109 — KingMidas VND 單寶箱
- TREASURE_PICK single-tier, 20 days, `2026-12-21 12` → `2027-01-10 12`, redeem `2027-01-11 12`
- platform `KINGMIDAS`, VND, grandPrize `10000000`, turnoverPerTicket `1999`,
  maxTicketPerPlayer `50`, presentPrizeNum `8`, adjust ±50
- prizes / probability: 2:40, 4:20, 7:20, 15:6, 20:6, 30:6, 50:2, 500:0 — EV 7.9
- games `{"KINGMIDAS":["298","304","278","277","297","248","203","155"]}`
- banner `…/Banner/11582KMVN2TR.webp`, background `…/Background/11582KMVN2TR_BG.webp`
- Vietnamese copy composed; day list is 20 rows at 11:00

### Still unanswered on these three
- VIP-point EX line rounding: ₱2,999 → 29 points and ₫1.999K → 19 points (floor). Confirm.
- VND thousands separator above 1,000: shipped as `₫ 1.999 K` (Vietnamese dot form). Confirm.
