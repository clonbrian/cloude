# Postman / API Field Rules

## Collection structure
File: `BonusEvent_Admin.postman_collection.json`

- **Collection variables**: `baseUrl` (default `https://testadmin.creditmps.com`) and `sessionCookie` (placeholder text only, e.g. `PASTE_YOUR_COOKIE_HERE` — never a real session value). Every request URL uses `{{baseUrl}}/admin/xxx`; every request has a `Cookie: {{sessionCookie}}` header. The user manages the real value via Postman's Cookie Manager (NOT the Headers tab — Postman silently strips manually-set `Cookie` headers on send, so real cookie values must go through Cookie Manager, while the collection JSON itself keeps the `{{sessionCookie}}` placeholder for documentation/consistency).
- **Permanent template items** — one per `presentType`/endpoint, kept forever as reference: Daily Mission (with Challenge), Roulette, Golden Egg, Rebate, Auto Redeem (Single-Tier), Auto Redeem (3-Tier), Instant Challenge, Treasure Pick (一般寶箱), Treasure Pick (三級寶箱) — two only; 單寶/多寶 is a `presentPrizeNum` value, not a third template — Signup, Raffle, Rank Record - Insert, Race Win - Insert, Query Rank Record Setting. Add a new one only when the user supplies a HAR for a genuinely new type.
- `{{baseUrl}}` covers both the test host (`testadmin.creditmps.com`, the collection default) and production (`admin.creditmps.com`). Real submissions often happen on production — that's the user's choice via the collection variable. Never hardcode either host into a request.
- **Query endpoints are the best validation source.** `findAllRankRecordSetting` (POST, **empty body, no Content-Type header**) returns every stored rank-record setting. When a user shares a HAR that includes a query response, mine it for real-world field distributions before trusting any single template item — see "Validating defaults against production history" below.
- **`Latest Activity`, `Latest Activity 2`, `Latest Activity 3`, …** — the numbered slots holding whatever Brian most recently asked to submit, one slot per activity, added and cleared as each brief needs. See "Numbered slots" below for the full rule. *(This line used to say there was a single slot, always overwritten. That was stale and contradicted the rule below.)*
- Endpoint `insertBonusEvent` uses **multipart/form-data**. Endpoint `insertRankRecordSetting` uses **application/x-www-form-urlencoded**. Don't mix the two.

## The 12:00 rule — all API date fields (settled; do not re-ask)

**Every date field in every request to this admin API uses hour `12` (12:00 GMT+8), for every currency and every `presentType`.** This is the server backend's time. It is NOT a market-local time and is NOT derived from the currency clearing-time table in `html-rules.md` — that table exists purely for player-facing HTML, banners, and announcements.

Applies to `startDate`, `endDate`, `bannerStartTime`, `drawFinishDate` on `insertBonusEvent`, and to `startTime` / `displayTime` on `insertRankRecordSetting`. Evidence: all 15 stored template items across PHP/MMK/VND/USD/MYR carry hour `12`, and 114 production RACE_WIN records do the same. Brian has confirmed this directly and has been asked more than once — **do not raise it again as a discrepancy to confirm.**

One legitimate exception exists and it is computed, never chosen: `redeemDeadlineDate` takes whatever hour falls out of its own formula (e.g. INSTANT_CHALLENGE's `endDate + challengeExpireHours` → `2026-10-01 00`). An hour other than `12` on that one field is expected.

A brief for an MMK activity that says "12pm" is correct as written. The 10:30 that belongs to MMK shows up only in the Burmese copy the player reads.

## updateTime / createTime
Always fetch the real current GMT+8 timestamp with actual milliseconds immediately before building the item:
```bash
TZ='Asia/Shanghai' date "+%Y-%m-%d %H:%M:%S.%3N"
```
Never hardcode `.000` milliseconds or a stale/arbitrary date.

**Only `insertBonusEvent` has these fields.** `insertRankRecordSetting` (RANK_RECORD / RACE_WIN) has **no** `updateTime` or `createTime` parameter — the server generates both. Don't add them, and don't run the date command for these two types. Server-generated fields that appear in query responses but must never be posted: `id`, `createTime`, `updateTime`, `nextRewardTime` (start + 1 day), `rankRecordHouseArray`, `rewardProgress`, and `latestSuccessSyncTime` (server sets it equal to `startTime`).

## Challenge-type activities
When `isAllowChallenge=true`:
- `requiredGames` is set EMPTY per platform, e.g. `{"JDB":[""]}` — do not list actual game IDs there.
- The actual game list goes in `challengeGames`, e.g. `{"JDB":["7003","14098","14100"]}`.
- This applies uniformly whenever `isAllowChallenge=true`, regardless of `presentType` (Daily Mission with challenge, Signup with challenge, etc.)

When a plain activity is NOT challenge-based (Roulette, Raffle, Treasure Pick, Auto Redeem, Golden Egg, etc.), the real game list goes in `requiredGames` instead, keyed by platform.

## isInstantPay
See `activity-codes.md` — driven purely by "3-tier/三級/三層" status, independent of whether the type is auto-redeem, treasure-pick, etc.

## Medal / Rank Reward settings (可以出現在任何活動類型)
Applies independent of `presentType` — Golden Egg, Treasure Pick, Roulette, etc. can all carry medal rewards:
- `isAllowRankReward`: `true`
- `rankRewardSetting`: JSON object that can contain a `"daily"` key, a `"weekly"` key, or both — each a comma-separated string of reward values (not a JSON array).
  ```json
  {"daily":"60,60,60,60,400,400,400,400,1000,1000","weekly":"300,300,300,300,300,800,800,800,1500,1500"}
  ```
- Reward value = base ticket unit (commonly 100) × multiplier stated in the brief. E.g. base 100: "60%" → 60, "3X" → 300, "4X" → 400, "5X" → 500, "8X" → 800, "10X" → 1000, "15X" → 1500.
- The count of values in the comma list = the count given (e.g. "日 50%×4, 3X×3, 5X×2" → 4 fives of 50, then 3 of 300, then 2 of 500 = 9 comma-separated values total).

## Brief lines that map to NO API field — don't hunt for one, don't ask

- **「可設定為公開」 / 「僅某某站台(m9 / inf / m7spin / agd88 等)會被打開」** — this is announcement copy describing which sites will publicise the event. It is not an API setting. `accessLevel` stays `public` (15/15 template items) and no site/agent list is posted. Confirmed by Brian; do not raise it as an open question again.
- **`c: 26W` cost notes** — see `activity-codes.md`. Compute the real figure and compare, but don't look for a field.

## Skin-specific required params
| presentType | Required field | Known values |
|---|---|---|
| GOLDEN_EGG | `skinName` | `"egg"` (only known value so far — ask/update this table if a new skin value shows up) |

## presentType-specific prizeDistribution shapes

### TREASURE_PICK / RAFFLE (single-tier, pool-based)
`prizeDistribution.prizes.<amount>` = (daily ticket count for that amount) × (total activity days). This is a fixed pool, not instant-pay-unlimited.

### AUTO_REDEEM / TREASURE_PICK 3-tier (instant-pay style)
`prizeDistribution` has `mini`/`major`/`mega` keys, each with:
```json
{
  "probability": {"<amount>": <pct>, ...},
  "adjust": {"min": -50, "max": 50},
  "prizes": {"<amount>": 2147483647, ...},
  "turnoverPerTicket": <tier turnover threshold>,
  "maxTicketPerPlayer": <tier daily/total cap>
}
```
`adjust.min`/`adjust.max` encode a "+/- X%" randomization note from the brief (e.g. "+/-50%" → `{"min": -50, "max": 50}`).
`prizes` values are `2147483647` (effectively unlimited) for instant-pay types — see activity-codes.md.

### REBATE
```json
{"minRebateTurnover": <threshold>, "prizes": {}, "rebateRatio": <decimal, e.g. 0.002 for 0.2%>}
```
No ticket concept — `presentPrizeNum: 0`, `maxTicketPerPlayer: 0`.

### INSTANT_CHALLENGE
```json
{
  "challengePrize": <base ticket amount>,
  "maxChallengePrizeInOneDay": <per-player DAILY prize cap>,
  "challengingGameCount": <e.g. 3 for "8挑3">,
  "maxTicketCountInOneDay": <per-player DAILY ticket count cap>,
  "calculatedGameType": "FH,SLOT,ARCADE,RNGTABLE",
  "prizes": {},
  "winlossCalculatedRate": <decimal, rebate rate on losses>,
  "calculatedPlatform": <provider's real platform code, e.g. "POCKET" for PG>,
  "turnoverCalculatedRate": <decimal, rebate rate on win turnover>
}
```
- **`prizes: {}` is always present and always empty** — INSTANT_CHALLENGE has no prize pool. Don't drop the key.
- **Every cap on this type is a DAILY cap** (confirmed by Brian). A brief saying "每人上限4萬, 上限張數2張" with no 每日 wording still means 4萬/day and 2張/day. Never read either as a whole-activity total, and don't ask.
- `challengePrize` is the *base* ticket value; the actual ticket is computed from the loss rebate, so it can exceed the base. That's why `maxChallengePrizeInOneDay` can sit well above `challengePrize × maxTicketCountInOneDay` without being an error — don't flag the gap.
- The brief's 「綁定流水 N 倍」 is **not** in `prizeDistribution` — it's the top-level `turnoverMultiplier`. Likewise 「票券 N 小時過期」 is top-level `challengeExpireHours`.

#### calculatedGameType — the complete code set
`LIVEARENA`, `LIVE`, `SPORTS`, `LOTTERY`, `FH`, `SLOT`, `ARCADE`, `RNGTABLE`

Comma-separated, no spaces. `FH` = fish/捕魚 — a brief writing "FISH" means `FH`. Use only codes from this list; if a brief names a category not on it, ask rather than inventing a code.

#### INSTANT_CHALLENGE top-level fields that differ from other types
| Field | Value |
|---|---|
| `isAllowChallenge` / `isForcingChallenge` / `isChallengeFailNoBonus` | all `true` |
| `turnoverMultiplier` | the brief's 綁定流水倍數 (other types leave this at `1`) |
| `challengeExpireHours` | the brief's 票券過期小時 (other types leave this at `1`) |
| `requiredGames` | `{"<PLATFORM>":[]}` — empty array. Note the Daily Mission template uses `[""]` instead; both forms are accepted, so match the template for the type you're building |
| `challengeGames` | `{"<PLATFORM>":["id","id",...]}` — the real 8挑3 game list |
| `presentPrizeNum`, `maxTicketPerPlayer` | `0` |
| `grandPrize`, `turnoverPerTicket`, `bonusMultiplier` | `1` |
| `isInstantPay` | `false` |
| `dailyMissionSetting`, `miniGamePrizeDistribution` | `{}` |

#### INSTANT_CHALLENGE date relationships
- `bannerStartTime` = `startDate`
- `drawFinishDate` = `startDate` **minus 1 day**, hour 12 (14/15 template items follow this; the Instant Challenge template's own value is an edit artifact — its `drawFinishDate` equals its `updateTime` date, so ignore that one)
- `redeemDeadlineDate` = `endDate` **plus `challengeExpireHours`** — the only field allowed an hour other than 12. A brief's 「(+N hours)」 / 「打流水結束」 note is stating exactly this, and it should reconcile to the same value; if it doesn't, say so.

### DAILY_MISSION

**The turnover ladder does not have to ascend.** Brian confirmed a `500 → 700 → 900 → 800` sequence is intentional, with the reward staying at 5 across the last two steps. Never flag a mid-ladder drop as a suspected typo, and never "fix" the ordering — transcribe the amounts exactly as the brief lists them, in brief order.

**`dailySchedule` length must equal the activity's day count.** Verified across the stored 21-day template and two 14-day builds. If a brief's ladder is shorter than the span (e.g. 14 steps for a 28-day activity), that is a genuine gap — ask which it is (ladder repeats / rest not yet supplied / dates wrong) rather than repeating the cycle or padding.

```json
{
  "missionSetting": {
    "1": {"action": "CHECK_IN", "atLeast": "1"},
    "2": {"action": "TURNOVER_REQUIRE_CHALLENGE", "atLeast": "<turnover amount>"},
    ...one entry per distinct turnover tier seen across the daily list...
  },
  "dailySchedule": [
    {"missionDate": "YYYY-MM-DD", "reward": "<reward amount>", "missions": ["1", "<tier id>"]},
    ...one entry per day of the activity...
  ],
  "isActiveCumulativeSetting": false
}
```
Every day's mission list includes `"1"` (check-in) plus whichever turnover-tier mission ID matches that day's requirement. Group consecutive days with identical turnover requirements under the same tier ID rather than creating a new tier per day.

## Field ↔ brief cross-checks to always run before finalizing
- Daily ticket counts × activity days == the "total" number the brief states (e.g. "300張(4.2K張)" for a 14-day activity → 300×14=4200 ✓)
- Number of games in `requiredGames`/`challengeGames` == number of games listed in the brief
- `presentPrizeNum` matches the type-specific convention — see "presentPrizeNum — the board size, not the prize count" below — unless the brief explicitly overrides it
- Activity day count recomputed independently, not just copied from the user's bracketed note

---

# RACE_WIN (快贏) — full field spec

Endpoint `insertRankRecordSetting`, `application/x-www-form-urlencoded`. No `bonusId`, no activity ID, no `updateTime`/`createTime`. Verified against 114 production RACE_WIN records.

## Fields carrying real values
| Field | Value | Notes |
|---|---|---|
| `presentType` | `RACE_WIN` | |
| `currency` / `walletCurrency` | market currency | both always the same value |
| `allowPlatform` | provider's **API** platform value | see activity-codes.md provider table — ID abbreviation ≠ API value for several providers |
| `startTime` | `YYYY-MM-DD HH:mm:ss` | activity start. **12:00 GMT+8 regardless of currency** — see "The 12:00 rule" above; this is the universal API convention, not a RACE_WIN quirk. Verified: MMK 29/31, PHP 53/55, USD 20/22, VND 6/6, BDT 1/1 |
| `rankDays` | whole days between start and end | recompute independently from the two timestamps |
| `displayTime` | activity **END** time | i.e. `startTime` + `rankDays`. This is NOT a "start showing" time despite the name — verify it equals the brief's end datetime |
| `displayOrder` | number in the activity label | `RACE2` → `2`, `LH2` → `2` (confirmed in production) |
| `beforeStartDisplayTime` | hours the event shows **before** start | from "設定 N 小時前露出". **Default 12** — 73/114 records, and confirmed by Brian after he corrected a record that had been submitted with 0 |
| `afterStartDisplayTime` | hours the event keeps showing **after** end | from "獎項領取後 N 小時後結束顯示". **Default 12** — 85/114 records, same confirmation |
| `rewardSetting` | JSON string, see below | |
| `tipText` | the promo block Brian supplies, **verbatim including its leading HTML comment** | Markers vary by language and are not interchangeable: `<!-- eventTipEN -->` for English copy (40 records), `<!-- 說明 -->` for localized copy such as Burmese/Vietnamese (22 records), and 45 records have no comment at all. Use exactly the marker Brian pastes; never substitute `eventTipEN` onto a non-English block. Body language still follows the currency (html-rules.md): MMK → Burmese, VND → Vietnamese, PHP → English |

## Fields that are always fixed / always empty for RACE_WIN
| Field | Value | Evidence |
|---|---|---|
| `allowGameType` | **EMPTY** | 109/114 null. The race is already pinned to one `gameId` inside `rewardSetting`, so the game-type filter is redundant. Do NOT fill in `SLOT,ARCADE` — that value belongs to RANK_RECORD, and the 2 RACE_WIN records carrying it are outliers. ⚠️ **The stored `Race Win (快贏) - Insert` template is one of those outliers**: it carries `SLOT,ARCADE` and `displayOrder: 1`. Copying the template wholesale reintroduces both errors — it happened on the `202612-PH-RACE3` build and was caught only by re-reading this table. Build RACE_WIN from this spec, then use the template for structure (headers, URL, field order) only |
| `weeklyOrderType` | `0` | 113/114, and confirmed by Brian after he corrected a record submitted with 1. Non-zero values are a RANK_RECORD concept (leaderboard sort), meaningless for a race |
| `monthlyOrderType` | `0` | 114/114 |
| `rankType` | `0` | 112/114 |
| `isOnlyWeek` | `0` | 114/114 |
| `amountLimit`, `winRateLimit`, `dailyRankLimit`, `weeklyRankLimit`, `monthlyRankLimit`, `reserveRanking` | empty | RACE_WIN has no ranking list, so no rank/qualification limits |
| `latestSuccessSyncTime`, `freeSpinExpiredTime`, `challengeLimitHour`, `turnoverMultiplier`, `challengeGames` | empty | 114/114 |
| `syncUserIds` | empty | 87/114 empty; only fill when the brief explicitly names a house/agent code |

### displayOrder mirrors the internal LH number
Brian's internal label carries it: `202608-LH4` → `displayOrder: 4`, `PHLH1` → `displayOrder: 1`, `202612-PH-RACE3` → `displayOrder: 3`. Take the digit from the label rather than asking — including when the label puts a market code in the middle (`PH-RACE3`).

## Cross-check the stated cost against rewardSetting

A RACE_WIN brief often carries a cost line (`c: 380,000`). It must equal `Σ (name × quotas)` across the tiers. `202612-PH-RACE3`: 80,000×1 + 15,000×10 + 5,000×30 = 380,000 ✓. A mismatch means a 次數 or a payout was mistyped — report it before building.

Also check each `tipText` line against its tier: the stated win threshold must equal `target` and the stated payout must equal `name`.

**Unit notation in `tipText` is Brian's, not yours.** He mixes 萬 shorthand into English copy — `202612-PH-RACE3` reads `The 1st 120W winner ...` alongside `500K` and `250K`, where the stored `JILI RACE WINNER` block uses `2M / 600K / 300K` throughout. `120W` = 1,200,000 and matches its `target`, so it is not an arithmetic error. Point out the inconsistency in one line and ship his wording; change it only if he says so.

## rewardSetting shape
```json
{"1":{"id":1,"name":"<prize amount>","quotas":<次數>,"target":<最快贏取金額>,"gameId":"<game ID>","nextQuotasInHours":"<週期小時>"},
 "2":{...}, "3":{...}}
```
- Object key = tier number as a string, and must equal that tier's `id`.
- `name` = the payout, as a **string**. `target` = the win amount that must be hit, as a **number**.
- `quotas` = 次數 (how many winners that tier pays out in total).
- `nextQuotasInHours` = 每個週期 N 小時, as a **string**. **Optional** — absent in 45/440 historical tiers. Include it whenever the brief states a 週期; omit the key entirely when it doesn't.
- `gameId` = the single game from the brief. **All tiers share the same `gameId`** — 114/114 records; a race is always on one game. If a brief lists more than one game, stop and ask.
- **A `gameId` belongs to exactly one platform.** The server rejects any mismatch, so `allowPlatform` and `gameId` must come from the same provider. When a brief's provider tag and its promo copy disagree about the provider (e.g. a brief labelled 快贏 for one provider carrying another provider's name in the `tipText`), the game ID is the reliable half — resolve the provider to whoever owns that game ID, don't change the game ID to fit a provider name. Known ownership from production RACE_WIN records:

  | Platform | gameIds seen |
  |---|---|
  | JILI | 49, 103, 109, 145, 223, 238, 240, 259, 523, 696, 720 |
  | JDB | 14065, 14093, 14098 (Fruity Bonanza Combo), 14100, 14104, 14116 (Pinata BON) |
  | YB | 1048, 1051, 1068 (Calavera Fiesta) |
  | POCKET (PG) | 108, 135, 1473388, 1492288 |
  | FACHAI | 22043, 22056, 22069, 22071 |
  | BNG | 259, 286 |
  | HACKSAW | 201079, 201119, 201204 |
  | ACEWIN | 1021 |
  | VERTEXPLAY | VP_230028_1 |

  Note `259` appears under both JILI and BNG, so ID ranges are a hint, not proof — when the brief's provider and game ID both look plausible, trust the brief's provider tag and let the server validate.
- Tier count = however many the brief lists. 3 is the norm (95/114) but 4, 5, 6 and 10 tiers all occur — never force it to 3.

## Cross-checks before finalizing a RACE_WIN request
- Each tier's `target`/`name` pair matches the corresponding line in `tipText` (e.g. `target: 1000000` ↔ "The 1st 1M winner can get 30,000").
- `startTime` + `rankDays` == `displayTime` == the brief's end datetime.
- Time-of-day on `startTime`/`displayTime` == 12:00 (NOT the currency clearing time — see the `startTime` row above).
- Tier count in `rewardSetting` == tier count in the brief == line count in `tipText`.
- The brief's cost note (`c: 26W` style) maps to **no API field**. Compute Σ(`name` × `quotas`) and compare; if it disagrees with the stated cost, flag it rather than adjusting any field to force a match.

## probability and prizes are INDEPENDENT — a mismatch is never an error

`probability` sets the draw odds; `prizes` sets each amount's stock cap. They are separate controls and **do not have to be proportional to each other.** Two amounts with the same stock but different odds (e.g. both `150張`, one at 20% and one at 15%) is perfectly valid — the higher-odds one simply exhausts its stock sooner. An earlier pass through this skill wrongly called that a contradiction; it is not.

**This bars treating a ratio mismatch as a finding, not looking at the ratio at all.** The `×ratio` smell test under "Checking the 張數 lines Brian sends back" is allowed and useful: it points at which row to re-read when a brief's own arithmetic already disagrees with itself. What is barred is reporting "these two don't match the probabilities" as a problem, or adjusting a stock figure to make them match. The ratio never settles anything on its own — the brief's stated total does.

The only hard requirement is that `probability` values sum to **100**.

**The brief's 每張價值 / per-ticket value is Brian's own cost estimate, not an API field.** It usually equals the probability-weighted expected value, so it is a useful sanity signal — but when it doesn't match, say so in one line and carry on building. It is never a blocker and never a reason to withhold the request. (Example: the JILI MYR nine-box brief stated 2.87 while the stated probabilities give 3.15; Brian confirmed the probabilities as written are what matters.)

## A stated 每張價值 that misses: build the brief's table, report the gap

Each tier or prize table carries a 每張價值. When it does not match the computed EV:

- **Probabilities sum to 100 → the stated value is the typo.** Build the amounts and probabilities exactly as written, say in one line what the EV actually is, and offer the one or two edits that would reach the stated figure. Do not apply them. `YBPHP3TP12211230` MEGA computed 61.85 against a stated 62.7 while MINI and Major matched to the cent; Brian's answer was 「照原文建」.
- **Probabilities do not sum to 100 → stop and ask.** Now two independent checks disagree and the table itself is in doubt.

Offering the candidate fixes is worth the line: for MEGA, `70 → 75` and `15 → 16% with 100 → 8%` both land exactly on 62.7, which tells Brian at a glance how small the slip was.

## presentPrizeNum — the board size, not the prize count

This field is how many things the player sees to pick from. For most types it is a **fixed number set by the activity's name**, and only two types read it off the prize list.

| presentType | Brief wording | presentPrizeNum | Fixed? |
|---|---|---|---|
| TREASURE_PICK | 單寶箱 / 三級單寶箱 | **1** | fixed — one box |
| TREASURE_PICK | 多寶箱 / 三級多寶箱 | **9** | fixed — nine boxes |
| RAFFLE | 戳戳樂 | **8** | fixed, and the server **enforces** `presentPrizeNum == prize count`, so the prize list must hold exactly 8 |
| RAFFLE_MULTI | 多重戳戳樂 | **24** | fixed, no server check, prize list free (production record: 9 prizes / 24) |
| ROULETTE | 輪盤 | **prize count** | variable — a wheel's segments *are* its prizes |
| GOLDEN_EGG | 金銀銅蛋 | **3** | fixed — the three eggs, independent of the prize count |
| DAILY_MISSION, SIGNUP | — | `1` | — |
| AUTO_REDEEM, REBATE, INSTANT_CHALLENGE | — | `0` | no ticket board at all |

The server rejects a RAFFLE whose number disagrees with its prize list:

```
{"error": "RAFFLE: Present Prize Num should be equal to Prize Distribution count:9"}
```

No other type is known to check, so a wrong number elsewhere ships silently — which is exactly what happened below.

### 單/多 and 單層/三級 are two independent axes

For the treasure-pick family, read the activity name twice:

| | 單寶 (1 box) | 多寶 (9 boxes) |
|---|---|---|
| **單層** (type code `TP`, flat `prizeDistribution`) | 單寶箱 → `presentPrizeNum: 1` | 多寶箱 → `9` |
| **三級** (type code `3TP`, `mini`/`major`/`mega`) | 三級單寶箱 → `1` | 三級多寶箱 → `9` |

The tier word decides the **type code and the `prizeDistribution` shape**. The 單/多 word decides **`presentPrizeNum` only**. Neither has anything to do with how many prizes are in the table.

⚠️ **This was got wrong and shipped.** On 2026-12-14 the question put to Brian offered `1` against `9(跟獎項數一樣)` — which wrongly treated "9" and "the prize count" as the same answer. He picked the second, so `BNGMMKTP12160103` went out with `9` (right number, wrong reason) and `KMVNDTP12210109` with `8` — a value that is on no list. Both briefs said 「單寶箱」, so both should have been `1`. Brian confirmed the rule on 2026-12-21 and said **not** to reissue the JSON: 「不用補json, 都已經開了」.

⚠️ **Never infer this field from a template whose board size and prize count happen to match.** The stored `YBPHPTP07160724` is a 多寶箱 with 9 prizes and `presentPrizeNum: 9`; Raffle and Roulette are both 8/8. Each fits "fixed board" and "prize count" equally well, which is how the ambiguity survived for weeks. Take the number from the activity's name, and treat a matching template as no evidence at all.

### Zero-probability prizes: keep or drop depends on the type
Briefs routinely list a headline amount at `0張 / 0%` (e.g. `金額：100 0張 0%`). Whether it belongs in `prizeDistribution` is type-specific:

- **RAFFLE — drop it.** The server checks `presentPrizeNum` against the prize count and the hole count is 8, so a 9th zero-probability entry breaks the activity. The stored Raffle template has no zero entries at all.
- **RAFFLE_MULTI — keep it.** Despite being a fixed 24-hole board, it carries no server check and its production record keeps `777` at 0% inside 9 prizes. Do **not** carry RAFFLE's drop rule across: an earlier version of this file grouped the two together and was wrong.
- **TREASURE_PICK — keep it.** The board size is fixed by the name, so the prize list is free and a 0% headline amount sits in it like any other.
- **ROULETTE — keep it.** The wheel segments are the prizes, so a 0% headline amount is a visible segment nobody lands on. 9 prizes means 9 segments.

Dropping a 0% entry (RAFFLE only) never disturbs the probability sum, so re-check that it still totals 100, and remove the amount from `prizeDisplayOrder` too.

## Checking the 張數 lines Brian sends back

He supplies stock as `<daily>張, <daily>*<days>= <total>張`, e.g. `1600張, 1600張*19=30.4k張`. Two checks, and the 2026-12-14 batch failed one of each:

1. **Re-do the multiplication.** `k` means thousands, so `4.75k` is 4,750. BNG's 2500 row read `500張, 500張*19= 4.75k張` — 500×19 is 9,500, not 4,750.
2. **Check the daily count against the probability ratio.** Within one activity the daily counts are almost always a constant multiple of the probability: BNG ×50 (32%→1600, 10%→500, 5%→250), ACEWIN ×30, KM ×20, JILI roulette ×10. A row that breaks the multiple is the suspect one. BNG's 2500 at 5% should be 250 by the ×50 rule — which agreed with the stated total and with the sibling 2000 row, so Brian confirmed 250.

Where the daily figure and the stated total disagree, **ask** — the stock is a cost commitment. Where the typo is only inside the arithmetic and the daily figure and the total already agree, say it in one line and build: the JILI roulette row read `370張, 740*22= 8140張`, and both 370 and 8,140 were right, so only the `740` in the middle was wrong.

The `×ratio` observation is a smell test, not a law — the Hacksaw 多戳 build deliberately broke it (see "Equal probability with unequal stock"). Use it to find the row to question, never to silently rewrite a figure.

## Brian re-sends only the delta

When he comes back to an activity already discussed he does not repeat the whole brief: 「有給過的數據我就不再給了喔, 只給部分的」 (2026-12-14). Merge the new lines into what is already on file — `references/pending-builds.md` for anything parked, and the conversation otherwise — rather than treating a short brief as a complete one. If a value is in neither place, ask for that value rather than for the brief again.

## Single-tier pool stock is not in the brief — ask, do not invent

A TREASURE_PICK single-tier or GOLDEN_EGG brief gives the per-player daily cap (「每天50張」) and the turnover per ticket, but usually **not** the per-prize stock that `prizeDistribution.prizes` needs. The stored records carry real figures (`5400 / 4500 / 3600`, `2400 / 2000 / 1000`) that are authored separately and are **not** probability-proportional, so they cannot be derived.

Brian's answer when asked (2026-12-14): 「我再補張數給你」. So **do not build the activity into a slot at all**:

1. Verify everything else so the numbers are ready.
2. Say in the reply that the activity is waiting on the 張數 and leave it out of the collection.
3. Record its parameters in `references/pending-builds.md` so no work is lost.
4. Build it into a slot only once the counts arrive.

⚠️ An earlier version of this rule said to park the activity in a slot with `prizes` zeroed and a `⚠️` warning in `request.description`. **That was wrong and Brian rejected it**: 「那三檔沒給數量的你放在裡面幹嘛, 根本不能設, 你就拿掉, 只放能設的」. A slot is for a request he can fire. Never fill a slot with something that cannot be submitted, and never invent a placeholder value to make it look complete.

## rankRewardSetting may be daily-only, and is not fixed at 10 values

Both single-tier records carry `{"daily": "..."}` with no `weekly` key at all (`YBPHPTP07160724`, `BNGPHPGE07230731`). A brief that lists only 日勛章 is therefore complete — **do not ask for a weekly ladder.** Add `weekly` only when the brief gives one.

The value count follows the brief, not a fixed 10: `4X*4, 9X*4, 21X*1` is 9 values (`400,400,400,400,900,900,900,900,2100`), and the stored records happen to carry 10. Ascending order still applies.

## Cross-check the 結束(+1) line against the range end

A brief's header reads `<start> ~ <end>(<N>日) <redeem> 結束(+N)`. The redeem date must equal the range end plus the stated offset — `+1` means one day later, 「同日結束」 means the same day. When it does not, one of the two is a typo and the day count usually says which.

**The explicitly written 結束 date wins over the `(+N)` label.** Two for two:

| Activity | Header | Conflict | Brian's call |
|---|---|---|---|
| `BNGMMKTP12160103` | `12/16~01/05(19日) 01/05結束(+1)` | range end = redeem despite `+1` | 12/16–01/04, redeem 01/05 — kept the written date and 19日, dropped the range end |
| `YBPHP3TP12211230` | `12/21~12/31(10日) 1/1結束(+0)` | `+0` but redeem written a day later | redeem **1/1** — kept the written date, `(+0)` was the typo |

So: take the written 結束 date, say in one line that the `(+N)` label disagreed, and do not ask. Still check the day count separately — it comes from the range, which these conflicts leave untouched. Check each header on its own; three other activities in the BNG batch were internally consistent.

## Container reset: restore from Brian's GitHub repo, not from the last output

The skill lives at **https://github.com/clonbrian/cloude** under `.claude/skills/bonus-event-ops/` — public, so it can be cloned read-only at any time. Push requires Brian's credentials, so he runs `update-skill.ps1` himself.

When the container resets and `/mnt/skills/user/` is gone, **clone the repo first** and restore from there:

```bash
cd /tmp && git clone -q --depth 1 https://github.com/clonbrian/cloude.git gh
cp -r /tmp/gh/.claude/skills/bonus-event-ops /tmp/pkg/
```

Restoring from `/mnt/user-data/outputs/bonus-event-ops.skill` instead has already cost one section — the "abbreviation is just naming" block in `activity-codes.md` vanished that way. The repo has version history; the output file is only ever the last snapshot.

**The repo can be behind.** Brian may batch several skill updates before running the script, which is fine — each package is a full snapshot, not a diff, so one run catches up every pending change. After restoring from the repo, diff it against the newest `.skill` in outputs and carry forward anything the repo is missing.

Also use the clone to answer "how far behind am I?" — compare the six files by hash, normalising `\r\n` to `\n` since Brian's `core.autocrlf` stores LF but checks out CRLF.

Note the Postman collection cannot be batched the way the rule files can: every activity overwrites `Latest Activity`, so a skipped import loses that activity's settings.

## COMMIT_MSG.txt accumulates until Brian pushes

Brian batches skill updates, so a package may sit undownloaded for several rounds. **Do not overwrite `COMMIT_MSG.txt` — append to it**, or the earlier rounds' descriptions are lost and the eventual commit message describes only the last change. This happened once: the REBATE rule shipped under a commit titled only "SIGNUP 的 bannerStartTime 要提前兩天".

Decide which to do by checking whether the repo has caught up:

```bash
cd /tmp && git clone -q --depth 1 https://github.com/clonbrian/cloude.git chk
# compare the six files (normalise \r\n to \n) against the .skill in outputs
```

- **Repo matches the last package** → he pushed; the old message is spent. Write a fresh `COMMIT_MSG.txt`.
- **Repo is behind** → the old message is still pending. Read it out of the existing zip and add the new round's lines to it.

```python
import zipfile
prev = zipfile.ZipFile('/mnt/user-data/outputs/bonus-event-ops.zip').read('COMMIT_MSG.txt').decode()
```

Keep the subject line a summary of everything pending, not just the newest item, and list each round's changes under its own file heading. The collection line always reflects the current `Latest Activity`, replacing any earlier collection line.

## registerCutoffTime — send it only when the brief excludes late registrations

A field in the `insertBonusEvent` form, sitting between `redeemDeadlineDate` and `activeHours`.

**Default: leave it empty.** Fill it only when the brief explicitly says players who registered after a given date cannot join — Brian: 「假設活動我有特別說幾月幾號以後註冊的玩家不能參加, 就需要填入這個參數, 不然就一律不帶值」.

| Brief says | `registerCutoffTime` |
|---|---|
| nothing about registration dates | empty |
| 「X月X日之後註冊的玩家不能參加」 | that date, `YYYY-MM-DD HH` at 12 like every other date field |

Do not infer a cutoff from the start date or from anything else — an absent cutoff means everyone can join, including players who register during the event.

## Prize amounts are JSON keys — a repeated amount silently loses its probability

In `prizeDistribution`, the amount is the **key** and the probability the value:

```json
"probability": {"2":20, "5":20, "8":20, "12":10}
```

So a brief listing the same amount twice — `金額：20 8%` on two lines — cannot be sent as written. JSON keeps only the last occurrence; the two are **not** added together:

```
written  {"2":40,"4":18,"7":18,"20":8,"20":8,"30":6,"50":2,"500":0}
parsed   {"2":40,"4":18,"7":18,"20":8,        "30":6,"50":2,"500":0}
```

The damage is not just a missing prize slot:

| | Intended | Actually sent |
|---|---|---|
| probability total | 100% | **92%** |
| expected value | 8.78 | 7.18 |

A total under 100 may be rejected outright, and if it isn't, payouts run below plan.

**When a brief repeats an amount, stop and ask.** Two fixes, and they are not equivalent:
- **merge** into one entry at the combined probability — same expected value, but one fewer prize slot on the board
- **correct one of them** to the amount that was meant — keeps the slot count and the probabilities as written

The JDB VND case was the second: `7 / 20 / 20 / 30` was meant to be `7 / 10 / 20 / 30`, which brought the expected value from 8.78 to 7.98. Never pick for him — the two outcomes differ.

## SIGNUP: Brian supplies bannerStartTime; never compute it

**Superseded:** an earlier rule said `bannerStartTime = startDate - 2 days`. Brian now supplies the date himself — 「註冊活動之後我都會提供給你 banner 要在哪一天提前顯示, 對應到的參數是 banner start time 那個」. Use what he gives, at 12:00, and do not derive it.

Example: `startDate` `2026-11-30 12` with 「這檔是 2026/11/27」 → `bannerStartTime` `2026-11-27 12`, which is three days early, not two. The gap varies by activity, which is why it cannot be computed.

If a SIGNUP brief has no banner date, ask for it — it is the one date that has no fallback. `drawFinishDate` is unaffected and stays `startDate - 1 day`.

Observed gaps so far: 3 days (`2026-11-30` start → `2026-11-27`), 3 days again (`2026-12-14` start → `2026-12-11`, `JILIPHPSI12140102`). Two data points, same gap — still not a formula. Ask every time, with the gaps above as menu options; a banner image URL in the brief is not a banner date.

### SIGNUP — the rest of the field spec

Verified against `W24JILIPHPSIGNUP` (the stored `Signup (with Challenge)` template) and rebuilt for `JILIPHPSI12140102`.

| Field | Value |
|---|---|
| type code in `bonusId` | `SI` |
| `maxTicketPerPlayer` | the 註冊即送 ticket count (3) — **not** a daily cap |
| `presentPrizeNum` | `1` |
| `turnoverPerPoint` | `0` — signup earns no VIP points, unlike every other type's `100` |
| `minBonusToMultiply` | `0` |
| `turnoverMultiplier` | the brief's 流水倍數 (22) |
| `challengeExpireHours` | the brief's 挑戰最長時數 (24) |
| `isAllowChallenge` / `isForcingChallenge` / `isChallengeFailNoBonus` | all `true` |
| `requiredGames` | `{"<PLATFORM>":[]}` — empty array, like INSTANT_CHALLENGE |
| `challengeGames` | the real challenge game list |
| `prizeDistribution` | `{"probability":{...},"adjust":{...},"prizes":{...}}` — carries `adjust`, no tier keys |
| `prizes` | daily ticket count × activity days (template: 7000 × 15 = 105000) |
| `redeemDeadlineDate` | `endDate` + `challengeExpireHours` |
| `signupBannerUrl` | the brief's banner URL |
| `gameHallBannerUrl` | **the same URL again** — Brian: 「註冊活動的 banner 跟 signup 的 img 都要幫我用同一張」 (2026-12-10). A signup brief supplies one image and both fields take it. The stored template's two different files (`…AU-4.webp` / `…AU-3.webp`) are the old way and are not the convention. `backgroundUrl` stays empty |
| `grandPrize` | the advertised headline figure (「廣告5000萬」→ `50000000`). The stored template's `1` is from an activity with no advertised amount, so it is not the convention. **Stated to Brian on the `JILIPHPSI12140102` build; not yet confirmed.** |

`hintHtml` and `infoHtml` are the bare comment markers; all the copy lives in `footerHtml`.

## SIGNUP needs no announcement title — never ask

Brian: 「暫時不需要公告, 之後如果我註冊如果漏給公告, 只要是註冊活動, 就不用再提醒了」. SIGNUP joins RACE_WIN and RANK_RECORD on the no-title list. Do not flag a missing EN title for a signup activity.

## The date line decides the day count — the 張數 lines may be stale

For any activity, **derive the day count from `startDate`~`endDate` only**: 「以後也是依照 2026/11/30 12:00pm~2026/12/13 12:00pm 這個時間去判斷到底要幾天, 下面有可能會錯」.

The per-prize 總量 figures and any 「N日共X張」 headline are carried over from the previous run of the same activity and routinely describe a different length. Recompute every total as `daily × actual days` and say what the old numbers implied.

Seen twice on SIGNUP: a 16-day activity whose totals were on 14 and 15 days, then a 13-day activity whose totals were all on 16.

## REBATE: recompute the copy's worked example

`prizeDistribution` is `{"minRebateTurnover": N, "prizes": {}, "rebateRatio": R}` where R is a decimal (0.3% is `0.003`). `presentPrizeNum` is `0` — rebate has no prize list.

**Always check the example sentence against the ratio**: `example_bet × rebateRatio` must equal the peso figure the copy states. This has been wrong once.

| Activity | Ratio | Threshold | Example bet | Copy says | Check |
|---|---|---|---|---|---|
| Hacksaw Sept | 1% | 100 | 100 | 1 peso | ✓ 100 × 0.01 = 1 |
| F1 Nov, as briefed | 0.3% | 100 | 100 | 3 peso | ✗ gives 0.30 |
| F1 Nov, corrected | 0.3% | 100 | **1000** | 3 peso | ✓ 1000 × 0.003 = 3 |

The September copy was right only because 1% of 100 happens to be 1, so the threshold and the example could share a number. Lowering the ratio breaks that coincidence — the stated payout follows the **digits of the percentage** in the brief ("0.3%" → "3 peso"), which is the mistake to look for.

Fix by raising the example bet until the payout is the round number the copy wants; leave `minRebateTurnover` at the briefed threshold. Also confirm the "no rebate" day in the example sits below the threshold.

`infoHtml` repeats the threshold (`Start to rebate R% after total bet>=₱N.`) — keep all three in step: `hintHtml`, `infoHtml`, and the field.

**Paste Brian's `>=` raw; never escape it to `&gt;=`.** Both the stored record and every brief write the bare character, and the browsers that render these pages accept it. Escaping is the technically correct HTML but it makes the copy differ from what Brian handed over, which is the thing he proofreads against.

A rebate brief carries one banner URL and no `_BG` variant, so it goes to `gameHallBannerUrl` and `backgroundUrl` stays empty — matching the stored record. `grandPrize` is `1` unless the brief advertises a headline figure.

## Two same-date 簽到 activities share one banner — fill it on only one

Brian (2026-12-10): 「之後假如我給你兩檔同日期的簽到活動, banner img 取隨便一個放就好, 因為我只要有一檔顯示就好, 不然會顯示兩檔一樣的 banner」.

A brief that pairs two DAILY_MISSION activities over the same date range normally carries one banner image for the pair (the filename often names both providers, e.g. `11581JDBKMMYDM1DA.webp` — ignore the filename either way, per the banner rule). Putting it on both makes the player see the same banner twice in the activity list.

So: **put the URL on one of the two and leave the other's `gameHallBannerUrl` empty.** Which one does not matter — default to the first activity in the brief so it is predictable, and say in one line which one got it.

This is recorded as Brian stated it: two 簽到 activities, same dates. The duplicate-display mechanism would apply to any same-banner pair, but do not extend the rule to other types without asking — over-generalising a confirmed rule has gone wrong before (see the RAFFLE / RAFFLE_MULTI 0% entry).

## A repeated brief: say so, do not rebuild

Brian sometimes re-sends a brief he has already had built, usually because he forgot it was done. **Tell him it is already built and stop** — 「之後如果有重複開到的, 你直接跟我說就好, 不要重新產一次」.

Check by `bonusId`: same provider, currency, type and dates means the same activity. Before building anything, compare the brief against what is currently in the two slots and against what has been built earlier in the conversation.

When the re-send carries something genuinely new — an EN title that was missing, a corrected date, an added game — say which part is new and supply **only that part**. An announcement title alone needs no rebuild at all; it lives outside the API request.

Rebuilding wastes his time twice: he downloads a file he already has, and he has to work out whether anything changed.

## Numbered slots: Latest Activity, Latest Activity 2, Latest Activity 3, ...

Brian's workflow, confirmed. One slot per activity to submit, in brief order:

| Activities in the brief | Where they go |
|---|---|
| one | `Latest Activity` only |
| two | `Latest Activity`, `Latest Activity 2` |
| three | `Latest Activity`, `Latest Activity 2`, `Latest Activity 3` |
| four | add `Latest Activity 4`, and so on — four arrived on 2026-12-10 |

**Always clear every slot the brief does not fill**, so no stale request is left sitting there to be fired by accident.

**Only submittable activities get a slot.** Count the activities that are actually ready, not the activities in the brief. One ready activity out of three means one filled slot and the rest cleared.

### Everything goes in THIS collection — never a separate file

Every build goes into the `Latest Activity` slots of `BonusEvent_Admin.postman_collection.json`. There is no other output. Do **not** create a second collection file, whatever the brief says — 「換另一個 JSON」 means the next delivery of this same file, not a new collection.

Brian lost a RACE_WIN build this way on 2026-12-14 and had to come back for it: 「我完全找不到你弄在哪, 以前規則都是弄在 LAST ACTIVITY, 但我在這找不到, 你不要再自己亂改規則」. A separate file imports as a separate collection in his Postman and he does not go looking for it.

If the slots are occupied by work he has not submitted yet, that is not a reason to open a new file — say so and ask which to overwrite.

**Add a slot when the brief needs one** — Brian asks for it in his own shorthand (「你幫我弄在 last 1 跟 2 &3」). Clone an existing slot item, blank every value, name it `Latest Activity N`, and insert it directly after `Latest Activity N-1`. Do not ask first; do not reuse a named template.

A brief's activities normally share one date range, but not always — the 2026/12 batch paired a 12-day PHP treasure pick with two 28-day VND daily missions in one message. Read each activity's dates from its own block.

Never write into a named permanent template (`Daily Mission (with Challenge)` and the rest stay as reference).

## Numbers in parentheses in a brief are Brian's own records — never ask

Figures that appear beside a ladder or a prize table and map to no setting are Brian's issuance/cost notes. Examples seen: `(300)1：完成流水20000元`, `每日預計送出2400~3800張票券`, `600~1500張`, `c: 3000W`, `總額<50W`, `每張價值12.4元`.

None of them is an API field. Compute what you can for a sanity signal, mention a mismatch in one line, and move on. **Brian has been asked about these more than once — do not ask again.**

The one exception worth raising: if the reward-to-turnover ratio looks wrong for the currency. Across markets it sits near 0.5–0.6% (MMK 20,000→100 is 0.50%; PHP 499→3 is 0.60%). An activity an order of magnitude off that is worth one line.

## Don't flag a small expected-value gap

The brief's 每張價值 is Brian's own figure. A difference of well under 1% is noise he does not want raised — 「差2.5沒差吧」 on a stated 450 against a computed 447.5.

Raise it only when the gap is material: roughly **5% or more**, or when it points at a specific wrong input (a probability that doesn't sum to 100, a prize amount that looks like a typo). Otherwise build with the probabilities as given and say nothing.

## Identical ladders across two providers are fine

Two providers in one campaign often share a date range; their ladders may be identical or different, and both are normal. Do not query a match.

## instantPaySetting.ticketExpireDays (3TP 領票期限)

Three-tier treasure pick (`3TP`) carries a top-level `instantPaySetting` key **inside** `prizeDistribution`, alongside `mega` / `mini` / `major`:

```json
{"mega":{...},"mini":{...},"major":{...},"instantPaySetting":{"ticketExpireDays":7}}
```

- The brief states it as 「領票期限N days」.
- **If the brief doesn't mention it, send `7`** — that is the server default and Brian's instruction: 「如果沒帶的話, 預設就是7, 我之後如果給你活動內容, 沒有講7, 你就自己帶7」.
- Always send the key explicitly rather than relying on the default, so the value is visible in the request.
- **Mirror it in the copy with the standard sentence below** — Brian wrote this himself after an earlier build stated only the N days and left out the Redeem Day ceiling. Two limits apply at once and players need both.

### Standard ticket-expiry sentence (use verbatim, gold `<strong>`)

| Language | Text |
|---|---|
| EN | `Tickets must be redeemed within N days of issue and no later than the Redeem Day, whichever comes first.` |
| Burmese | `တိကက်များကို ထုတ်ပေးသည့်နေ့မှ ၇ ရက်အတွင်းနှင့် Redeem Day မကျော်မီ ရယူရပါမည်။` (swap `၇` for the actual N in Burmese numerals) |

`Redeem Day` stays in English in the Burmese line — it is the name of a UI element.

Wrap both in `<span style="color:#FFD700;"><strong>…</strong></span>`. Never trim this line when fitting a field under the 4000-byte cap; cut redundancy elsewhere.

Applies to every type that carries `ticketExpireDays`.

Stored 3TP templates predate this field and do not carry it — their absence is not evidence against it.

**AUTO_REDEEM (`3AR`) does NOT carry it.** There is nothing to redeem — the bonus is credited automatically the moment the turnover threshold is hit — so `prizeDistribution` holds only `mega`/`mini`/`major` with no `instantPaySetting` key, and the copy gets neither the ticket-expiry sentence nor the "cleared if unclaimed" line. The stored VND record `SVVND3AR07150730` confirms this. The rule above is for the treasure-pick side of the 3-tier family (`3TP`), where the player clicks a box.

## 寶箱只有兩種:一般寶箱與三級寶箱

Brian: 「就只有三級寶箱 & 一般寶箱」。Everything else is a flag on one of those two, not a separate activity:

| Variant | What it actually is |
|---|---|
| 單寶箱 / 多寶箱 | `presentPrizeNum` 1 or 9 — same type, different board size. Applies to the 三級 type too: 三級單寶箱 is `1`, 三級多寶箱 is `9` |
| 即時發放 / Instant Pay | `isInstantPay: true` on either type |
| 帶勛章 | `isAllowRankReward: true` + `rankRewardSetting` |

**Instant Pay is not 自爆.** They behave alike (no manual claim) but are different `presentType` values — `TREASURE_PICK` vs `AUTO_REDEEM`. An earlier collection carried a template named 「三單寶箱自爆」 that was actually a TREASURE_PICK; the name mixed two activity types and has been removed.

The collection now holds exactly two treasure-pick templates — `Treasure Pick (一般寶箱)` and `Treasure Pick (三級寶箱)`. Do not add a third for a flag combination; set the flag on one of these.

## RAFFLE_MULTI (多重戳戳樂) — field conventions

Verified against production record `YBPHPRM08180827` (YB / PHP, 10 days, now stored as the `Raffle Multi (多重戳戳樂)` template).

| Field | Value |
|---|---|
| `presentType` | `RAFFLE_MULTI` |
| type code in `bonusId` | `RM` — `YBPHPRM08180827` follows the standard scheme (start 08/18, end 08/28 → `0827` = end − 1) |
| `presentPrizeNum` | **24**, always — not the prize count |
| `prizeDistribution` | `{"probability": {...}, "prizes": {...}}`, no `adjust` key |
| `isInstantPay` / `isJackpotMode` / `isAllowChallenge` / `isAllowRankReward` | all `false` |
| `bonusMultiplier` / `turnoverMultiplier` / `minBonusToMultiply` / `challengeExpireHours` | all `1` |
| `issueType` | `1` |
| `prizeDisplayOrder` | comma-separated amounts including the 0% one |

`prizes` values are the whole-run totals (700/day × 10 days = 7000), the same convention as Roulette and Raffle. A brief that lists both — `400張(3200張)` — gives the daily count first and the total in parentheses; post the **total**, and check it equals daily × days before doing so.

### Equal probability with unequal stock — flag once, then build as given

In the stored record, prizes sharing a probability share a stock (18.4% → 7000 each). A brief can still break that: the Hacksaw `HSPHPRM12121219` build had `24` and `32` both at 13% but 260 vs 60 tickets a day, so the 32 bucket empties roughly four times sooner.

It is not an arithmetic error — `prizes` is a cap and `probability` is the draw weight, and both the 100% sum and the stated 每張價值 still came out exact. Say it in one line and build Brian's numbers. Do **not** "fix" the stock to match the probabilities: the daily total (2,000) was deliberate, and rebalancing would change his cost plan.

HTML is the Treasure-Pick-single-tier family: day list plus an `EX:` block in `hintHtml`, gold `<strong>` highlights in `footerHtml`, four system spans in `infoHtml`.

Note this record's copy writes `₱ 5,500` with a space, as does the Raffle template. That is legacy formatting, not a convention to follow — Brian: 「有沒有空格沒差, 你好管控就好」. Use the single PHP rule in `html-rules.md` (`₱3,900`, no space) for every type, including the Raffle family.

## "無限張" has no sentinel value — pick the same-type template's number

A brief saying a tier is 無限張 / unlimited does **not** map to a magic constant. The stored templates disagree:

| Template | mega `maxTicketPerPlayer` |
|---|---|
| Auto Redeem 3-tier (VND) | `100` |
| Treasure Pick 3-tier Instant Pay (MMK) | `1000` |
| Treasure Pick 3-tier + Medal (PHP) | `9999` |

`maxTicketPerPlayer` at tier level is a **daily** cap (the SVCASINO build's 每人每天1張 tiers use `1`). "Unlimited" just needs a number the tier's turnover threshold makes unreachable — at 30,000 per ticket, `100` already means 3,000,000 turnover in a day.

Rule: use the value from the **same activity type's** template, and say which number you used in one line so Brian can raise it. When the brief gives an explicit count instead (e.g. 設定2000張), use that number directly.

The HTML always reads "Players can receive unlimited tickets" regardless of the number — that line is not derived from this field.

## rankType 3 (週累計贏額) — field conventions

Mirror image of rankType 0. **Verified**: the JILI PHLH1 weekly board (`startTime` 2026-11-04, `rankDays` 14, `weeklyRankLimit` 5) submitted successfully with exactly the field values below, so the empty-vs-`0` encoding is now confirmed rather than inferred. The 35 stored records from `findAllRankRecordSetting` remain the source for the majority patterns.

| Field | rankType 3 | rankType 0 | Evidence |
|---|---|---|---|
| `weeklyRankLimit` | the ranking count | send empty | 15/35 use 5, 8/35 use 6 |
| `dailyRankLimit` | **send empty** (stored as `0`) — confirmed by a successful insert | the ranking count | 28/35 stored as 0 |
| `monthlyRankLimit` | **send empty** (stored as `0`) — confirmed | send empty | 35/35 stored as 0 |
| `weeklyOrderType` | `1` | `0` | 27/35 vs 131/140 |
| `isOnlyWeek` | `1` (true) | `0` (false) | 27/35 vs 134/140 |
| `allowGameType` | `SLOT,ARCADE,FH,RNGTABLE` | `SLOT,ARCADE` | 27/35 vs 121/140 — the two types differ, don't copy across |
| `rankDays` | 14 is the norm | varies | 28/35 |
| `reserveRanking` | `2` | `2` | 24/35 |

`rewardSetting` puts the prizes under `weekly` and sends `[{"name":"0","quotas":0}]` placeholders for `daily` and `monthly` — the inverse of a daily board.

### tipText vs settings — the full cross-check

Brian expects `tipText` to be verified against the settings, not just transcribed. Run **all** of these before shipping; report any mismatch and ask which side is right rather than silently picking one.

| # | Check | How |
|---|---|---|
| 1 | Prize amounts | every `Nth Prize X` in the copy matches `rewardSetting` in rank order, including grouped ranks (`4th/5th`, `6th~9th`) against `quotas` |
| 2 | Rank count | `List N Ranking` == the sum of `quotas` == `dailyRankLimit` (or `weeklyRankLimit` for a weekly board) |
| 3 | Date range | both ends match `startTime` and `startTime + rankDays`, **month and year included** |
| 4 | Threshold | the peso/K figure in the rule sentence matches `amountLimit` (or `winRateLimit`) |
| 5 | Platform | the name before `Platform` matches `allowPlatform`'s brand name |
| 6 | **Board period** | the copy's wording matches `rankType`. `Daily Reward` / `Single Win` belongs to a daily board; `Weekly Reward` / `Weekly Total Win` to a weekly one. A daily board whose copy says Weekly — or the reverse — is a real error, not a wording nit |
| 7 | **Game scope** | `(Any games)` vs `(Slot Games)` matches `allowGameType` — `SLOT` alone should not read "Any games" |

Errors caught by these in practice: a 4-prize board whose copy said `List 5`, prize amounts shifted by one rank, a start date written as August for a September activity, a start date missing its year while the end date had one. The JILI `PHLH2` brief (2026/12) tripped checks 1 and 3 at once — copy said `2nd Prize 100,000` against `rewardSetting` 120,000, and `23rd December` against an end of 12/24. Brian chose the settings both times, so the copy was corrected.

**Check 3's end date is `startTime + rankDays` — the actual end, not end − 1.** Unlike `bonusId`, which uses end − 1, the copy states the real closing timestamp: the stored BNG record runs 08-12 + 14 days and its copy reads `26th August 2026 12:00 pm.`. Year on the end date only, matching that record.

When a cross-check fails, ask with a selection menu rather than picking a side — Brian prefers choosing, and the answer is usually "the settings are right, fix the copy", but not always.

The hidden `<!--將會隱藏 ... 將會隱藏-->` weekly block is boilerplate carried in every brief — it is commented out, so its figures need no check.

### allowGameType wording in a weekly brief

「全總類遊戲, 包含 fish/e-table/slot/arcade」 maps straight to `SLOT,ARCADE,FH,RNGTABLE` — fish is `FH`, e-table is `RNGTABLE`. That is also the majority value for rankType 3 (27/35), so a brief naming all four categories and the stored pattern agree.

A `tipText` platform line with no parenthetical (`JILI Platform`, not `JILI Platform(Any games)`) is consistent with the all-categories scope; check 7 passes.

### The rule sentence in tipText identifies the type
Each stored record's own `tipText` `number_2` line states its ranking rule, and the four types separate cleanly with no overlap. This is what the rankType decode was derived from:

| rankType | Rule sentence keyword | Sample count |
|---|---|---|
| 0 | **Single** Winning amount / single bet | 19+18+9 |
| 1 | Winning **Ratio** / win rate | — |
| 2 | **Daily Wager** | — |
| 3 | **Weekly Total Winning** amount | 11+4+3 |

When a brief's mode wording is ambiguous, match it against this table rather than guessing from the field values.

## rankRewardSetting (勛章) — values are PERCENTAGES

Used by `insertBonusEvent` types that carry medals (TREASURE_PICK 3-tier, GOLDEN_EGG). Not to be confused with RANK_RECORD's `rewardSetting`, which holds absolute amounts.

Comma-separated string of exactly 10 values per period, ranked positions 1–10. **The numbers are percentages, not currency amounts**: `50` = 50%, `300` = 3X, `600` = 6X, `1200` = 12X. Confirmed by Brian.

```
{"daily":"50,50,50,50,50,300,300,300,600,600","weekly":"300,300,300,300,300,600,600,600,1200,1200"}
```

A brief written as 「日勛章 50%*5, 3X*3, 6X*2」 maps position by position: 5 entries of `50`, then 3 of `300`, then 2 of `600`. Multiply any `NX` by 100; drop the `%` sign from a percentage. The 5/3/2 grouping matches the stored template (`50,50,50,50,50,300,300,300,500,500` = 50%×5, 3X×3, 5X×2).

Set `isAllowRankReward: true` whenever this field is populated; types without medals leave it `false` and the field empty. Medal payouts render from this field automatically — **no medal line goes in the HTML.**

# RANK_RECORD (龍虎榜/排行榜) — full field spec

Same endpoint and encoding as RACE_WIN: `POST /admin/insertRankRecordSetting`, `application/x-www-form-urlencoded`, 29 fields, **no `updateTime`/`createTime`** (server-generated). There is no `bonusId` on this endpoint — leaderboards are not given an activity ID like `insertBonusEvent` types are.

## rankType decodes the leaderboard variant — this is the field that matters

Derived from 354 production records pulled from `findAllRankRecordSetting`:

| `rankType` | Variant | Chinese | Threshold field | Records |
|---|---|---|---|---|
| **0** | Single Winning amount | **單筆贏額** | `amountLimit` | 253 |
| **1** | Winning Ratio / win rate | **單筆倍數** | `winRateLimit` | 20 |
| **2** | Daily Wager / turnover | **日流水** | `amountLimit` | 46 |
| **3** | Weekly Total Winning amount | **週累計贏額** | `amountLimit` | 35 |

The threshold split is clean and exclusive — among RANK_RECORD rows: rankType 0 has `amountLimit` set in 139/140 and `winRateLimit` set in 0; rankType 1 is the exact inverse (0 and 18/18); rankTypes 2 and 3 are 46/46 and 35/35 on `amountLimit`. **Set exactly one threshold field and leave the other empty.** Decoded from the `number_2` rule sentence in each record's own `tipText`, so the mapping is the platform's own wording, not an inference.

Note `rankType` is a RANK_RECORD concept. RACE_WIN rows also carry `rankType: 0`, but with `amountLimit: 0` — for RACE_WIN it is filler, not a variant selector.

## rankType 0 (單筆贏額) — field conventions

| Field | Value | Evidence (of 140 rankType-0 RANK_RECORD rows) |
|---|---|---|
| `rankType` | `0` | |
| `amountLimit` | the single-bet win threshold from the brief | 139/140 populated |
| `winRateLimit` | **empty** | 0/140 populated |
| `allowGameType` | `SLOT,ARCADE` | 121/140; `SLOT` alone in 19. Unlike RACE_WIN, this **is** filled for RANK_RECORD |
| `dailyRankLimit` | how many ranks the board shows | varies with the brief (10/7/5/9 common) |
| `weeklyRankLimit` / `monthlyRankLimit` | **send empty** on insert | The `0` seen in `findAllRankRecordSetting` output is the server's default *after* it stores an empty value — do not copy it back into a request. Two verified-successful production inserts (LH4 BNG, LH1 JDB) both sent these empty. Same for `winRateLimit` on a rankType-0 board, and for `challengeLimitHour` / `turnoverMultiplier` / `challengeGames` / `syncUserIds` / `latestSuccessSyncTime`. |
| `weeklyOrderType` / `monthlyOrderType` | `0` | 131/140 and 139/140 |
| `isOnlyWeek` | `0` | 134/140 |
| `reserveRanking` | from the brief; `2` is most common | 2 (51), 0 (39), 3 (31) |
| `challengeLimitHour`, `turnoverMultiplier`, `challengeGames`, `syncUserIds`, `latestSuccessSyncTime` | empty | |

`amountLimit` reference values by market, for sanity-checking a brief — not for filling in blind: PHP 2,000 / 10,000 / 5,000 · MMK 50,000 / 500,000 · VND 500 · USD 1 / 10.

## Date fields

- `startTime` — 12:00 GMT+8, per the 12:00 rule (131/138 land on 04:00 UTC = 12:00 GMT+8)
- **`displayTime` = `startTime` + `rankDays`** — 128/138 confirm; treat a mismatch as an error to query
- **`freeSpinExpiredTime` = `displayTime`** — 132/140
- `beforeStartDisplayTime` / `afterStartDisplayTime` — `0` for RANK_RECORD (RACE_WIN uses 12)

### displayOrder mirrors the internal LH number
Brian's internal label carries it: `202608-LH4` → `displayOrder: 4`, `PHLH1` → `displayOrder: 1`, `202612-PH-RACE3` → `displayOrder: 3`. Take the digit from the label rather than asking — including when the label puts a market code in the middle (`PH-RACE3`).

## Cross-check the stated cost against rewardSetting

A RACE_WIN brief often carries a cost line (`c: 380,000`). It must equal `Σ (name × quotas)` across the tiers. `202612-PH-RACE3`: 80,000×1 + 15,000×10 + 5,000×30 = 380,000 ✓. A mismatch means a 次數 or a payout was mistyped — report it before building.

Also check each `tipText` line against its tier: the stated win threshold must equal `target` and the stated payout must equal `name`.

**Unit notation in `tipText` is Brian's, not yours.** He mixes 萬 shorthand into English copy — `202612-PH-RACE3` reads `The 1st 120W winner ...` alongside `500K` and `250K`, where the stored `JILI RACE WINNER` block uses `2M / 600K / 300K` throughout. `120W` = 1,200,000 and matches its `target`, so it is not an arithmetic error. Point out the inconsistency in one line and ship his wording; change it only if he says so.

## rewardSetting shape

```json
{"daily":[{"name":"12000","quotas":1},{"name":"5000","quotas":1},{"name":"1500","quotas":1},
          {"name":"1000","quotas":1},{"name":"500","quotas":1}],
 "weekly":[{"name":"0","quotas":0}],
 "monthly":[{"name":"0","quotas":0}]}
```

`name` is the prize amount as a **string**, `quotas` the number of winners at that rank. Array order is rank order, 1st place first. **Unused periods are not omitted** — send a single placeholder `[{"name":"0","quotas":0}]` for `weekly`/`monthly` when the board is daily-only.

## Cross-checks before finalizing a RANK_RECORD request

Run all of these. Two of them caught real errors in a production submission (`202608-LH4`, BNG PHP, submitted live with both wrong):

1. **`tipText` prize list must match `rewardSetting` rank-for-rank.** The live BNG record pays 12,000 / 5,000 / 1,500 / 1,000 / 500 but its copy advertises 12,000 / 5,000 / 2,000 / 1,500 / 500 — an extra tier inserted at 3rd place shifted everything below it, and the advertised total (21,000) exceeds what is actually paid (20,000).
2. **The date range in `tipText` must equal `startTime` ~ `startTime + rankDays`.** That same record starts 26 Aug with `rankDays: 14`, so it ends 9 **September** — the copy says "9th August". Also check both dates carry the year.
3. `dailyRankLimit` must equal the number of `rewardSetting.daily` entries (accounting for `quotas` > 1 spanning a range like "3rd~5th").
4. Exactly one of `amountLimit` / `winRateLimit` is set, matching `rankType`.
5. `displayTime` and `freeSpinExpiredTime` both equal `startTime + rankDays`.

# Validating defaults against production history

A single template item in the collection is one data point and can carry an outlier value — the Race Win template's `allowGameType: SLOT,ARCADE` was copied from a 2-in-114 exception and propagated into a generated request. When a HAR containing a `findAll*` response is available:

1. Parse the response array, filter by `presentType`.
2. Build a value distribution per field (`collections.Counter`).
3. Sort by `createTime` and look at the ~12 most recent records — recent convention beats all-time counts when they disagree.
4. Prefer the dominant/recent value over the template's value, and record the finding in this file.

## Reconciling a user's own submission HAR
When the user submits an activity by hand and shares the HAR to compare against generated output, diff every field and sort the deltas into three buckets:
- **Generated output wrong** → fix it and write the rule here.
- **User's submission disagrees with the brief AND with historical convention** → this is a probable data-entry slip in a live record. Flag it plainly with the evidence (brief line + history counts) and ask; do NOT silently adopt it as the new rule, and do NOT silently "correct" their live record either.
- **Both defensible** → ask which they want as the standing convention.

A successful `{"status":"200","message":"success"}` response only means the payload was well-formed. It is not evidence that every value was intended.

# Reading the response: HTTP 200 does not mean accepted

`insertRankRecordSetting` returns **HTTP 200 for rejections too**, signalling failure only in the body:
```json
{"status":"200","message":"success"}          // accepted, record created
{"error":"GameId not found: 1068,platform: JILI"}   // REJECTED, nothing created
```
Always read the body and check for an `error` key before reporting a submission as done — a HAR entry showing status 200 proves nothing on its own. Observed rejection: `GameId not found: <gameId>,platform: <PLATFORM>` means the game ID does not belong to that platform. Fix the **platform**, not the game ID (see the gameId ownership rule above).

When a HAR contains both an insert and a following `findAll*`, reconcile them: confirm the new record actually exists in the query response, check its stored values, and check whether earlier records were deleted. A record ID present in an older HAR but missing from a newer one means it was removed — say so rather than assuming the earlier submission is still live.

# updateRankRecordSetting — correcting an existing RANK_RECORD / RACE_WIN

An already-created record can be edited in place. Endpoint `updateRankRecordSetting`, `application/x-www-form-urlencoded`, and the response is the bare string `1` — not JSON, so don't try to parse it as `{"status":...}`.

## It takes 25 fields, and the differences from insert matter
- **Adds** `id` — the record's ID from a `findAll*` response. Required.
- **Drops** `startTime`, `weeklyOrderType`, `monthlyOrderType`, `isOnlyWeek`, `walletCurrency`. **These five cannot be changed by an update.** A record submitted with the wrong `weeklyOrderType` must be deleted and re-inserted — observed in production: an update fixed `beforeStartDisplayTime`/`afterStartDisplayTime` from 0 to 12 but left `weeklyOrderType` at 1, and the record was then deleted and re-created to fix it.
- Empty-value encoding differs from insert: numeric fields go as `0` (`amountLimit`, `dailyRankLimit`, `weeklyRankLimit`, `monthlyRankLimit`, `reserveRanking`, `challengeLimitHour`, `turnoverMultiplier`, `rankType`), while `winRateLimit` and `freeSpinExpiredTime` go as a literal `-` (hyphen), not an empty string.
- `latestSuccessSyncTime` is echoed back with the record's `startTime` value rather than left empty.

## Field list
`id`, `currency`, `syncUserIds`, `allowPlatform`, `allowGameType`, `amountLimit`, `winRateLimit`, `dailyRankLimit`, `weeklyRankLimit`, `monthlyRankLimit`, `reserveRanking`, `latestSuccessSyncTime`, `beforeStartDisplayTime`, `afterStartDisplayTime`, `freeSpinExpiredTime`, `displayTime`, `displayOrder`, `challengeLimitHour`, `turnoverMultiplier`, `challengeGames`, `rewardSetting`, `tipText`, `rankType`, `rankDays`, `presentType`

## Choosing update vs. delete-and-reinsert
| What's wrong | Action |
|---|---|
| `beforeStartDisplayTime` / `afterStartDisplayTime`, prize table, tipText, `displayTime`, `displayOrder`, `rankDays`, platform, game | `updateRankRecordSetting` |
| `startTime`, `weeklyOrderType`, `monthlyOrderType`, `isOnlyWeek`, `walletCurrency` | delete + `insertRankRecordSetting` again (the record ID will change) |

Before proposing either, get the record `id` from a `findAll*` response — never guess it, and never assume an ID from an older HAR is still live.
