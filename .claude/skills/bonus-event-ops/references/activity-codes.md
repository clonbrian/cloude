# Activity ID Naming & Type Codes

## Activity ID format
```
[GameProvider][Currency][TypeCode][StartMMDD][EndMMDD-1]
```
- The end-date component is ALWAYS the day before the actual end date, regardless of any "+0"/"+1" redemption-deadline note the user gives (that note affects the `redeemDeadlineDate` API field, not the ID's date math — these are two separate concepts).
- Full currency code always used (e.g. `JILIUSDDM`, never `JILIUDM`).
- This naming scheme applies to `insertBonusEvent`-type activities. `insertRankRecordSetting` activities (Rank Record / Race Win, see below) have NO bonusId field at all — don't invent one.
- SIGNUP-type activities also don't need to follow the date-suffix convention if the user has their own internal label — confirm with the user which convention they want for SIGNUP IDs going forward (default to the standard date-based scheme unless told otherwise).

## Game IDs are NOT always numeric

`requiredGames` / `challengeGames` values are **strings, and the string content varies by provider**. Never assume a numeric ID or coerce one.

| Provider | Game ID style | Example |
|---|---|---|
| JILI / JDB / ACEWIN / BNG | short numeric string | `"1007"`, `"14100"`, `"259"` |
| MGGAMING | prefixed alphanumeric slug | `"SMG_boltsOfZeusCoinGrid"`, `"P5_pocketAce"`, `"P6_faFaMahjong"` |
| PLAYSTAR | dashed catalogue code, fixed width | `"PSS-ON-00174"`, `"PSS-ON-00166"`, `"PSS-ON-00127"` |
| VERTEXPLAY | underscored serial | `"VP_230001_1"`, `"VP_230036_1"`, `"VP_230043_1"` |
| COMBO | bare CamelCase slug, no prefix | `"WildBuffalo"`, `"RailroadGold"`, `"AztecsTreasure"` |

The MGGAMING prefixes (`SMG_`, `P5_`, `P6_`) are part of the ID and differ between games within the same activity — they are not a provider-wide constant, so copy each one exactly as the brief gives it. When a brief writes the ID in parentheses after the game name, that parenthesised value is the ID verbatim.

## Multiple providers in one activity

`platform` accepts a comma-separated list — production has a `FACHAI,JILI` record. `requiredGames` / `challengeGames` are keyed by provider, so a two-provider activity looks like `{"ACEWIN":["1007"],"MGGAMING":["P5_pocketAce"]}`.

But **a brief naming two providers is normally two activities, not one.** The per-provider split is now the established pattern — three campaigns confirm it, each sharing one internal number across separate submissions with their own `bonusId`:

| Campaign | Providers | bonusIds |
|---|---|---|
| `202608-PHDM3` | ACEWIN / MG | `AWPHPDM08310913`, `MGPHPDM08310913` |
| `BDDM1` | PLAYSTAR / JILI | `PSBDTDM09071004`, `JILIBDTDM09071004` |
| `202609-VNDM2` | JDB / JILI | `JDBVNDDM09211004`, `JILIVNDDM09211004` |

Note the second and third campaigns pair different providers on identical dates but with **different ladders and game lists** — so never copy one provider's settings across to the other. Build each from its own brief.

Default to the split without asking. Only a brief that explicitly says one activity covers both providers calls for the comma-separated `platform` form.

## Provider abbreviation quirks (ID text vs. API field value)
Some providers use a short form in the activity ID/display text but a different, longer/different string in the actual API `platform` field. Always check this table before generating an API request — using the wrong one silently fails.

| Provider | ID / display text uses | API `platform` field uses |
|---|---|---|
| SVCASINO | `SV` | `SVCASINO` (full name) |
| PG | `PG` | `POCKET` — confirmed in production |
| Hacksaw | `HS` | `HACKSAW` — confirmed in production |
| FaChai | `FC` | `FACHAI` — confirmed in production |
| JILI | `JILI` | `JILI` (no mismatch) |
| JDB | `JDB` | `JDB` (no mismatch) |
| BNG | `BNG` | `BNG` (no mismatch) |
| YB | `YB` | `YB` (no mismatch) — confirmed in production |
| ACEWIN | `AW` — two-word-initials pattern; used in `AWPHPGE12201227` (2026-12-14) and stated to Brian without objection | `ACEWIN` |
| MG / MicroGaming | `MG` — Brian writes "MG" in briefs | `MGGAMING` — confirmed in production (1 record) |
| PLAYSTAR | `PS` — confirmed by Brian | `PLAYSTAR` — confirmed by Brian (absent from the 354-record production sample) |
| F1 | `F1` | `F1` — confirmed by Brian (absent from the collection and from the production sample) |
| KingMidas | `KM` | `KINGMIDAS` — confirmed by Brian. Note the ID abbreviation `KM` does **not** shorten the API value; they are unrelated strings |
| JolliPlay | `JP` | `JOLLIPLAY` — confirmed by Brian |
| ICF | `ICF` | `ICF` — confirmed by Brian. In-house platform; also the schema name in his SQL (`icf.bonus_ticket`). its game ID is `1`, so `challengeGames` reads `{"ICF":["1"]}`. When Brian says 「遊戲清單就 ICF 就好」 he is naming the game, not asking for the whole platform — ask for the ID rather than filling `[""]` |
| VERTEXPLAY | `VP` — confirmed by Brian | `VERTEXPLAY` — confirmed in production |
| COMBO | `CB` | `COMBO` — confirmed by Brian 2026-12-14. Game IDs are bare CamelCase slugs with no provider prefix (`WildBuffalo`, `RailroadGold`, `AztecsTreasure`), so the ID style gives no hint about the API value — asking was the only way |

Values above marked "confirmed in production" were verified against stored `allowPlatform` values in a `findAllRankRecordSetting` response. If a new provider is encountered with a possible mismatch, ask the user to confirm rather than assuming the ID abbreviation equals the API value — and if a query-response HAR is available, read the real value out of it instead of asking.

## Market-code prefix ambiguity
A 2-letter market prefix in an activity label (e.g. "MY1", "PH2", "MM1") is NOT the same thing as an ISO currency code, and can be ambiguous — e.g. "MY" could mean Myanmar (MMK) or Malaysia (MYR). Cross-check against the currency symbol used in the brief/promo copy (K→MMK, RM→MYR, ₱→PHP, ₫→VND, ৳→BDT) before locking in a currency, and ask the user to confirm if there's any doubt. Getting this wrong cascades into wrong clearing time, wrong symbol, wrong language, and a wrong activity ID.

## Three different names per provider — do not mix them up

Each provider can carry three distinct strings, and putting one in another's slot is a real error:

| Slot | What it is | Example |
|---|---|---|
| `bonusId` prefix | the short internal abbreviation | `VP`, `SV`, `PG`, `HS`, `FC` |
| `allowPlatform` / `platform` | the exact API value, matched server-side | `VERTEXPLAY`, `SVCASINO`, `POCKET`, `HACKSAW`, `FACHAI` |
| copy (`tipText`, HTML) | the brand name players recognise | `VERTEXPLAY`, `PGSoft`, `Hacksaw`, `SEXY` |

**The `bonusId` has a length limit, so a long provider name must be abbreviated there.** Brian: 「bonusid 一樣要縮寫喔, 不然塞不下」. Never put a long API value like `JOLLIPLAY` or `KINGMIDAS` into the ID. House pattern is two letters from the two word parts:

| API value | ID |
|---|---|
| SVCASINO / HACKSAW / FACHAI / VERTEXPLAY / PLAYSTAR / KINGMIDAS / JOLLIPLAY / POCKET | `SV` / `HS` / `FC` / `VP` / `PS` / `KM` / `JP` / `PG` |
| JILI / JDB / BNG / YB / F1 / MGGAMING | `JILI` / `JDB` / `BNG` / `YB` / `F1` / `MG` |

Brian leaves the choice to Claude — pick by this pattern, use it, and state it in one line.

**Abbreviations belong in `bonusId` only** — Brian: 「以後縮寫統一都用在 bonus id 就好」. Never write `VP Platform(...)` in `tipText`; write the brand name.

Production copy is inconsistent (FACHAI's tipText says `FC` in 15 records, `Fachai` in 3), so do not take a single record as the pattern. Known brand spellings for copy:

| API value | Copy |
|---|---|
| POCKET | PGSoft |
| SEXYBCRT | SEXY |
| HACKSAW | Hacksaw |
| VERTEXPLAY | VERTEXPLAY |
| FACHAI | Fachai |
| BNG / JDB / JILI / YB / RELAX | same as the API value |

When a provider isn't listed here, use the API value in copy and say which you used.

Reminder: RANK_RECORD (`insertRankRecordSetting`) has **no `bonusId` field at all**, so the abbreviation never comes up for 龍虎榜 — Brian confirmed 「LH 不用填 bonus id」.

## Banner filenames are NOT evidence for anything

UI names the banner files ad hoc, and the suffix in them does **not** track the activity type code. `10697JDBPHPRA.webp` and `11211BNGPHPRA.webp` both end in `RA` while the type code for 戳戳樂 is `RF`. Brian confirmed: 「BANNER的取名都不要管,那是ui隨便命名的」.

Store `gameHallBannerUrl` / `backgroundUrl` exactly as given and **never read the filename at all** — not to infer a type code, not to infer a provider, and **not to raise a question about it either.**

That last part matters: a filename like `11173HACKSAWPLAYSTARPHPDA.webp` on a Hacksaw-only activity looks like a mismatch, but UI names these files however it likes and sharing one image across activities is normal. Asking "is this banner wrong?" is still treating the filename as evidence, and Brian has had to say so twice. Paste the path in, say nothing about it.

The table below is the only source for type codes.

Likewise the Raffle template's `bonusId` `W23JDBPHP` is a legacy week-number format, not a pattern to copy — build the ID from the standard scheme.

### Markdown links: take the text, say nothing

A pasted banner often arrives as `[path](url)` where the two halves differ — the chat client auto-links and sometimes reuses an unrelated URL. **Take the text inside the square brackets, drop the href, and do not mention the difference.** It is not a mismatch to report; it is how the paste works.

Reporting it is the same banner fussing Brian has already stopped twice. Three strikes now: inferring a provider from a filename, questioning a filename that looked wrong for the activity, and flagging a markdown href. The rule is simply: **paste the path in and move on.**


## Activity type code table (insertBonusEvent, `presentType` field)
| presentType | Code |
|---|---|
| TREASURE_PICK (single-tier / 單層寶箱) | TP |
| TREASURE_PICK (3-tier / 三層寶箱) | 3TP |
<!-- 單層寶箱 ≠ 單寶箱. 單層/三級 is the tier count and picks the code above;
     單寶/多寶 is the box count and only sets presentPrizeNum (api-rules.md). -->
| ROULETTE | RL |
| RAFFLE (戳戳樂) | RF |
| RAFFLE_MULTI (多重戳戳樂) | RM |
| MARIOSLOT | MS |
| SIGNUP (註冊) | SIG |
| AUTO_REDEEM (single-tier / 單層自爆) | AR |
| AUTO_REDEEM (3-tier / 三層自爆) | 3AR |
| DAILY_MISSION (簽到) | DM |
| GOLDEN_EGG | GE |
| JACKPOT | JP |
| REBATE | RB |
| INSTANT_CHALLENGE | IC |
| JACKPOT_INSTANT_PAY | JIP |

Provider prefix in an activity name (e.g. `*FC挑戰簽到遊戲：Star Hunter` or `*JILI三級單寶箱`) — the leading provider tag before the activity-type Chinese description is the `platform`/ID provider segment.

## Rank Record family (separate API — no bonusId, no presentType code table entry above)
These go to `insertRankRecordSetting`, NOT `insertBonusEvent`. Completely different field schema (see `references/api-rules.md`).

| Chinese label | presentType |
|---|---|
| LH / 龍虎榜 / 排行榜 | `RANK_RECORD` |
| 快贏 | `RACE_WIN` |

The number in a label like "LH2" or "RACE2" is the `displayOrder` API field value, not part of any ID — this API has no ID field at all. Confirmed in production for both families, and it applies to a market-prefix label too — the number is wherever it appears in the label: `202608-PH-RACE2` → `displayOrder: 2`, and `MM2 JDB快贏` → `displayOrder: 2`. "LH" / "RACE" themselves are just Brian's internal shorthand for the activity family, not something to write into any parameter.

## Cost notes in a brief (`c: 26W`)
A `c:` line is Brian's internal cost/budget estimate. It maps to **no API field in any activity type** — don't hunt for one and don't bend a real field to fit it. Compute the actual maximum payout from the prize table and compare: for RACE_WIN that's Σ(prize × quotas). If the two disagree, say so with both numbers and let Brian decide. Observed case: a brief said `c: 26W` while the prize table summed to 21W, and the computed figure was the correct one — the brief's note was a typo. So compute it every time and raise the mismatch; don't assume the brief's estimate is authoritative, and equally don't adjust any field to make the numbers agree.

## presentPrizeNum conventions by type

**Moved.** The single source of truth is "presentPrizeNum — the board size, not the prize count" in `references/api-rules.md`. Do not keep a second copy here.

A duplicate table used to live at this spot and drifted: it still said ROULETTE was the **game** count, long after Brian corrected that to the prize count (「輪盤是輪盤阿.. 又不是抽抽樂」), and it was the only place recording that 單寶箱 is `1` while a separate section elsewhere claimed the prize count. Two tables disagreeing is how `KMVNDTP12210109` shipped with `8`.

## isInstantPay logic
Set `true` whenever the activity type is a "三級/三層" (3-tier) variant — 3AR (三級自爆), 3TP (三層寶箱), or any other 3-tier variant — regardless of whether it's structurally an "auto redeem" or a "treasure pick." This is what unlocks the `mini`/`major`/`mega` three-level `prizeDistribution` structure. Single-tier variants of the same base type are `false`.

For 3-tier `prizeDistribution.<mini|major|mega>.prizes`, when the activity is instant-pay style (auto-issued, no fixed total pool), set every prize count to `2147483647` (effectively unlimited) rather than trying to compute a total from daily-count × days — instant-pay tickets aren't capped by a pre-allocated pool, only by `turnoverPerTicket` and `maxTicketPerPlayer`.

## "Unlimited tickets" ≠ a fixed magic number
When a brief says "無限張(設定N張)" (unlimited, but capped at N for system purposes), use the actual N the user gives — don't default to a fixed placeholder like 9999 unless the user explicitly says to use that. If the user says "無限張" with no number at all, ask what cap to use rather than guessing.
