# HTML Generation Rules

## Currency → clearing time (PLAYER-FACING TEXT ONLY)
| Currency | Clearing time |
|---|---|
| PHP | 12:00 PM |
| VND | 11:00 AM |
| MMK | 10:30 AM |
| BDT | 10:00 AM |
| CAD / USD | 00:00 |
| MYR | 12:00 PM |

⚠️ **This table NEVER touches an API field.** It governs only what a player reads: HTML body copy, banner text, and announcement text. It is the local display time shown to that market.

**Every API date field, in every endpoint, for every currency, uses 12:00 GMT+8** — that is the server's backend time, not a market-local time. Do not "convert" a 12:00 in a brief into a currency clearing time, and do not flag the two as a discrepancy needing confirmation. See "The 12:00 rule" in `api-rules.md`. Verified against all 15 stored template items (PHP, MMK, VND, USD, MYR — 15/15 at hour `12`), and confirmed directly by Brian.

So a single MMK activity legitimately carries **both** times: `startDate = 2026-08-24 12` in the API request, and "10:30 AM" in the Burmese HTML the player sees. That is correct and expected, not a contradiction.

### Why the table looks the way it does
The clearing times are not arbitrary — each is the server's 12:00 GMT+8 expressed in that market's own timezone:

| Currency | Market timezone | 12:00 GMT+8 becomes |
|---|---|---|
| PHP / MYR | UTC+8 | 12:00 PM |
| VND | UTC+7 | 11:00 AM |
| MMK | UTC+6:30 | 10:30 AM |
| BDT | UTC+6 | 10:00 AM |

## HTML fields are capped at 4000 bytes (Oracle VARCHAR2)

Each of `hintHtml`, `footerHtml`, `infoHtml`, `multiplyHtml` is bound to an Oracle `VARCHAR2`, so a field over **4000 bytes of UTF-8** is rejected:

```
ORA-01461: can bind a LONG value only for insert into a LONG column
```

The error names no field, so measure all of them when it appears.

**Count bytes, not characters.** Burmese and Bengali are 3 bytes per character, so bilingual copy reaches the cap fast — a 22-day Burmese+English day list came out at 7,537 bytes on the first attempt.

Where the budget goes, and what to cut first:

| Part | Typical cost | Lever |
|---|---|---|
| day list, long date form | ~340 bytes × days | **use the short form** `၀၈/၁၀ ၁၂:၀၀ ~ ၀၉/၁၀ ၁၂:၀၀` per row |
| full date range | ~330 bytes | keep — it appears once |
| tier summary block | ~720 bytes | drop the localized half of `Max Payout :`, it labels a number |
| a long bilingual sentence | 400–800 bytes | compress the **localized** half, leave the English canonical text alone |
| `<span style="color:#FFD700;">` | 31 bytes each | keep; they are the agreed styling |

**The long date form Brian specified is for the overall activity period, which appears once — not for every row of the day list.** Using it per row is what blew the budget; the day list keeps the compact form the other templates already use.

When compressing, cut redundancy in the translated line rather than dropping a rule. Example: the LV1→LV2→LV3 unlock sentence repeated "after reaching the max ticket amount" twice in Burmese; collapsing it to `LV1 ပြည့်မီပါက LV2၊ LV2 ပြည့်မီပါက LV3 ကို လော့ခ်ဖွင့်မည်ဖြစ်သည်။` saved 245 bytes with no loss of meaning.

**Check every HTML field's byte length before shipping any build**, not only bilingual ones.

## MYR is a Burmese-speaking market — bilingual copy, not Malay

⚠️ **This reverses an earlier decision.** Brian first confirmed MYR copy should be Malay and one activity shipped that way; he has since corrected it. MYR uses **Burmese and English together**. The ringgit is the currency, but the players are Burmese — the brand list gives it away (`shwe777`, `mykyat`, `Yarzar`). Do not write Malay for MYR.

**Format: one Burmese line, then the English line, paired.** Put both inside the same `<li>` separated by `<br>` so they stay together.

```
၂၀၂၆ ခုနှစ် အောက်တိုဘာလ ၈ ရက်၊ နေ့လယ် ၁၂:၀၀ နာရီ ~ ၂၀၂၆ ခုနှစ် အောက်တိုဘာလ ၃၀ ရက်၊ နေ့လယ် ၁၂:၀၀ နာရီ
8th Oct. 2026, 12:00 PM ~ 30th Oct, 2026, 12:00 PM
```

- **Burmese line uses Burmese numerals** (`၂၀၂၆`, `၈`, `၁၂:၀၀`); the English line uses Arabic.
- Burmese date form: `<year> ခုနှစ် <month>လ <day> ရက်၊ <time of day> <hh:mm> နာရီ`
- English date form: `8th Oct. 2026, 12:00 PM`
- Clearing time stays 12:00 PM (MYR is UTC+8) — only the script changes, not the hour.

Burmese numerals: `၀၁၂၃၄၅၆၇၈၉`

| Month | Burmese |
|---|---|
| Jan–Jun | ဇန်နဝါရီလ / ဖေဖော်ဝါရီလ / မတ်လ / ဧပြီလ / မေလ / ဇွန်လ |
| Jul–Dec | ဇူလိုင်လ / ဩဂုတ်လ / စက်တင်ဘာလ / အောက်တိုဘာလ / နိုဝင်ဘာလ / ဒီဇင်ဘာလ |

Times of day: `နံနက်` morning, `နေ့လယ်` midday, `ညနေ` evening, `ည` night.

**The announcement title also gets a Burmese version** for MYR — so the three variants are EN / 簡中 / Burmese, same as MMK.

The Malay glossary in `html-templates.md` is kept for reference only; no market currently uses it.

### Clearing time is a per-market substitution, not part of the skeleton

When reusing another activity's HTML as a structure, **the clearing time is a value to swap, not text to copy.** A JILI PHP template carries `12:00 PM` because PHP clears at noon; the same structure built for VND must read `11:00 AM` everywhere. This has been got wrong once — a VND 三級寶箱 shipped with 26 instances of `12:00 PM` copied straight from a PHP template.

Every place the market time appears has to change together:
- the `hintHtml` day list (both ends of every row)
- any "rewards will be cleared at …" line in `footerHtml`
- any redemption-deadline line

After building, grep the finished HTML for time strings and confirm they all match the market's clearing time from the table above. One stray value means the copy contradicts itself.

## The one-line rule for every timestamp (settled)

> **API parameter → server time. Player-facing HTML → converted to market time.**

Confirmed by Brian. It covers every timestamp in both workstreams, including ones with no dedicated rule elsewhere.

| | Timezone | Clock format | Example |
|---|---|---|---|
| Any API field (`startDate`, `endDate`, `bannerStartTime`, `drawFinishDate`, `redeemDeadlineDate`, `startTime`, `displayTime`) | GMT+8 server time, never converted | **24-hour** (`YYYY-MM-DD HH`, hour `00`–`23`) | `2026-10-01 00` |
| Any timestamp inside `infoHtml` / `hintHtml` / `footerHtml` / `tipText` / banner / announcement | converted to the market's timezone | **12-hour AM/PM**, date as `DD-MM-YYYY` | `30-09-2026 10:30 PM` |

Both rows above describe the *same instant* — an MMK activity ending `2026-10-01 00` on the server correctly reads `30-09-2026 10:30 PM` to a Burmese player. Never "reconcile" the two by making them match; a mismatch of exactly the market's UTC offset from GMT+8 is the proof they're right.

⚠️ Writing `00:00` as `12:00 AM` in an API field is a format error — API hours are 24-hour and never carry AM/PM.

## Currency → symbol

### Thousands separators are MANDATORY
**Every money figure of 1,000 or more takes comma thousands separators in HTML copy.** Write `K 90,000`, not `K90000`; `₱3,600`, not `₱3600`. This applies to all currencies and all activity types.

Verified against stored templates: separators are present in every item except the Rebate and Instant Challenge templates, both already flagged as carrying stale content. Those two are not precedent — the ~40 other occurrences are. Amounts under 1,000 take no separator (`K 100`, `₱1`).

Note this is a *display* convention only. API `prizeDistribution` and other numeric fields stay as bare integers with no separators.

### Space after the symbol — per currency
| Currency | Symbol format | Space? | Evidence |
|---|---|---|---|
| MMK | `K 90,000`, `K 100`, `K 1` | **yes** | 10/10 stored occurrences (Roulette, Treasure Pick 3-Tier) |
| VND | **`₫ 100 K`** — see the VND note below | **yes** | 2/2 |
| MYR | `RM 100` | **yes** | — |
| PHP | `₱3,600`, `₱100`, `₱1` | **no** | Brian-confirmed as the single rule for all types. Raffle / Raffle Multi templates carry `₱ 3,900` with a space — legacy, do not copy |
| BDT | `৳` | no | — |
| CAD | `CA$` | no | — |
| USD | `$` | no | — |

⚠️ A past Claude output wrote MMK as `K90000` — no space *and* no separator, wrong on both counts. Check this table rather than copying whatever the previous activity's HTML happened to use.

### VND is displayed at 1:1000 — the trailing `K` is mandatory
VND figures are shown in thousands, so **every VND amount in player-facing copy carries a `K` suffix**. `₫ 100 K` means 100,000 dong. Dropping the K understates the amount by 1000× and is a serious error, not a formatting nit.

**The API value and the displayed number are THE SAME — `K` is a label, not a conversion.** VND API fields are themselves already expressed in thousands-units, so no arithmetic happens between the API and the HTML:

| API field value | HTML copy |
|---|---|
| `turnoverPerPoint` = `100` | `₫ 100 K` |
| `1000` | `₫ 1000 K` |

Evidence: the stored VND item (Auto Redeem 3-Tier) has `turnoverPerPoint` = 100 and its Vietnamese copy reads `₫ 100 K` — the same 100, with K appended. Its `prizeDistribution` tiers (mini 5–500, mega 40–8888) only make sense as thousands: 8,888 dong would be worth a few US cents, impossible for a mega jackpot, while 8,888 K = ~8.9M dong is plausible. Contrast PHP's Golden Egg, whose tiers (2–500) are literal pesos with no scaling.

⚠️ **Never multiply or divide a VND figure when moving between the brief, the API, and the HTML.** An earlier version of this file wrongly stated that API fields carry the "full unscaled value" (e.g. `100000` for 100,000 dong). That is wrong and would inflate every VND amount 1000×. Brian corrected it.

| Context | Correct | Wrong |
|---|---|---|
| Rate line | `Cược ... đủ ₫ 100 K để nhận 1 Điểm VIP MPS` | `₫ 100` |
| Non-equivalence line | `1 Điểm VIP MPS không tương đương với ₫ 1 (K).` | `₫ 1` |

Note the second form: when the amount stands alone as a unit reference rather than a sum to bet, the K goes **in parentheses** — `₫ 1 (K)`. Both forms are taken from the stored VND item and both are Brian-confirmed.

**Unverified:** no stored VND example reaches 1,000, so whether a displayed VND number of 1,000+ takes a thousands separator (`₫ 1,000 K` vs `₫ 1000 K`) is not established. Ask Brian the first time it comes up rather than assuming.

### The third title must actually differ from the EN one

If the market-language version comes out identical to the EN title, the translation was skipped. Month names and season words **do** get translated even though the market reads English fine — otherwise the three-language set is really two.

| EN | TL (Tagalog) |
|---|---|
| Hacksaw **October** Bonus | HACKSAW **OKTUBRE** BONUS |

Tagalog months: Enero, Pebrero, Marso, Abril, Mayo, Hunyo, Hulyo, Agosto, Setyembre, Oktubre, Nobyembre, Disyembre.

Words that genuinely stay English in TL and ms: `BONUS`, `EVENT`, the provider name. Everything else gets translated.

### Translate every word of the EN title, including "Event"

An EN title ending in **Event** needs that word carried into the other two versions. Dropping it is a real omission, not a stylistic choice — Brian has corrected it once.

| EN | 簡中 | Burmese |
|---|---|---|
| JILI Autumn Bonus **Event** | JILI 秋季奖金**活动** | JILI ဆောင်းဦးရာသီ ဘောနပ်စ်**ပွဲ** |
| SVCASINO Summer Bonus | SVCASINO 夏季奖金 | SVCASINO နွေရာသီ ဘောနပ်စ် |

`ပွဲ` is the Burmese for event/festival and 活动 the Chinese — append them only when the EN title actually carries "Event". The second row has none, so neither translation adds one.

Burmese season words: `နွေရာသီ` summer, `မိုးရာသီ` rainy, `ဆောင်းဦးရာသီ` autumn (literally early-cold), `ဆောင်းရာသီ` winter.

### Season words in tropical markets
Neither the Philippines nor Malaysia has an autumn — both are tropical with wet/dry seasons only. The words exist and are understood (`TAGLAGAS` in Tagalog, `MUSIM LURUH` in Malay; Indonesian uses `musim gugur`), so translate them straight for a title, but mention once that the seasonal association won't land locally. Renaming the activity is Brian's call, not a translation fix.

Worked examples: `JILI Autumn Bonus Event` → 簡中 `JILI 秋季奖金活动`, TL `JILI TAGLAGAS BONUS EVENT`, ms `JILI BONUS MUSIM LURUH`. `BONUS` and `EVENT` stay in English in both TL and ms — that is the local gambling-copy convention.

## Currency → HTML content language
| Currency | Language |
|---|---|
| PHP | **English** (not Tagalog — Tagalog/TL is ONLY used for the third Announcement title, never for HTML body text) |
| MMK | Burmese (MY) |
| VND | Vietnamese (VI) |
| BDT | Bengali (BN) |
| CAD (Quebec) | French (FR) |
| MYR | **Burmese + English, bilingual** — see the MYR section below. NOT Malay |

Rewrite the ENTIRE HTML body into the target language. Do not leave the template's original language in place. Currency symbols and HTML tags/attributes/comments stay as-is; only human-readable text is translated.

### Numerals are per activity type — check the approved copy, do not assume
An earlier version of this file claimed numbers always stay in Arabic numerals. **That is wrong.** Two independent approved templates contradict it:

| Activity type | Numeral style | Evidence |
|---|---|---|
| DAILY_MISSION | **native numerals** for the day count, and small counts **spelled out as a word** | BDT: `২১টি দৈনিক মিশন`, `মাত্র তিনটি YB গেম` (Brian-approved). MMK: `၂၁ ခု`, `၃` |
| INSTANT_CHALLENGE | Arabic | `3 ခု`, `18X`, `12 နာရီ` (Brian-approved) |
| AUTO_REDEEM 3-tier | Arabic | `8 ခု`, `K 90,000` (Brian-approved) |

Dates and money amounts stay in Arabic numerals in every type — only counts follow the table above. Native numerals are a **style** choice, not a comprehension one — Bengali and Burmese readers read Arabic numerals fluently, so this never justifies stopping to ask. Match the approved copy for the type when one exists (it keeps new activities consistent with the ones already live), and when none exists pick either and say which you used. When building a type with no approved copy on file, say which convention you used so Brian can correct it.

## One game whose name IS the platform — drop the count and the name list

Some providers run a single game that carries the platform's own name. The usual sentence ("Only N <provider> games are included in the daily missions: <names>") then doubles the word up — *Only 1 ICF game ... : ICF* — so for these, drop both the count and the list.

| Provider | Game ID | `challengeGames` |
|---|---|---|
| ICF | `1` — Brian: 「ICF的遊戲固定為"1" 不會有其他的」 | `{"ICF":["1"]}` |
| SVCASINO | `SVCASINO` — brief writes it as `SVCASINO(SVCASINO)` | `{"SVCASINO":["SVCASINO"]}` |

| Language | Line |
|---|---|
| EN | `Only the {PROVIDER} game is included in the daily missions.` |
| VI | `Chỉ trò chơi {PROVIDER} được bao gồm trong nhiệm vụ hàng ngày.` |

The `("GO")` pointer stays. Never ask for a game list for either provider again.

**The parenthesised value after a game name is the ID verbatim** (activity-codes.md says the same). `ICF (1)` → `"1"`; `SVCASINO(SVCASINO)` → `"SVCASINO"`. When the brief supplies it that way there is nothing to confirm — the ICF episode (where `[""]` was filled instead of the real ID) was a case of the brief *not* carrying the parenthesised form, not a reason to re-ask when it does.

## Label every announcement title with its language code

Brian: 「以後你給的公告標題要給我語系代碼」. Present the set as a table with the code in its own column, never prose.

| Code | Language | Used for |
|---|---|---|
| `en` | English | every activity |
| `zh-CN` | 简体中文 | every activity |
| `tl` | Tagalog | PHP |
| `my` | Burmese | MMK **and MYR** |
| `vi` | Vietnamese | VND |
| `bn` | Bengali | BDT |
| — | — | CAD / USD take no third title, English only |

`my` is Burmese. Do not confuse it with `ms` (Malay) or `mr` (Marathi) — and note that the MYR market takes `my`, because its players are Burmese even though the currency is the ringgit.

## Four types get NO announcement title

RACE_WIN and RANK_RECORD go through `insertRankRecordSetting` and are not announced — Brian: 「racewin 跟 LH 都不用公告標題, 其他活動才需要」. SIGNUP and INSTANT_CHALLENGE were added later, each after Brian confirmed he never supplies one. Produce no title set for any of the four, and never flag a missing one.

**Never mine `tipText` for an EN title.** Its `<li class="tit">` line (`JILI RACE WINNER`, `BNG Single Win Tournament`) is the heading shown inside the activity page, not an announcement name. Treating it as one produced a three-language set for a RACE_WIN that needed none.

| Type | Announcement title |
|---|---|
| RACE_WIN (快贏) | none |
| RANK_RECORD (龍虎榜 / LH) | none |
| SIGNUP (註冊) | none — Brian confirmed, do not ask |
| INSTANT_CHALLENGE (即時挑戰) | none — Brian confirmed, do not ask |
| every `insertBonusEvent` type | yes — three languages |

For the types that do need one, the EN title comes from the brief, normally on its own line near the end alongside `grandPrize` and the date range.

**No EN title in the brief → produce no title set at all, and do not ask.** Brian: 「之後如果我沒給標題, 你就不給我公告的各語系標題了」 (2026-12-10). This supersedes the earlier instruction to ask for a missing title, and it applies to every type, including the ones in the table above that normally get three languages. A tagline is not a title: `Enjoy a thrilling 0.2% rebate on JILI games!` sits where a title would and is banner copy, so the JILI `JILIPHPRB12121227` rebate shipped with no titles. Never infer one from the activity name, the HTML or `tipText`.

## Deliver announcement titles unprompted (settled)

**When the brief carries an EN title, the build includes the 3-language announcement titles in the reply — Brian does not have to ask.** He confirmed this: 「公告標題以後直接給吧」. When it does not, see the rule above: give none and say nothing.

Recognising the input: a brief's **trailing block** carries the announcement material, separate from the settings above it. It typically looks like

```
JILI Autumn Bonus Event          <- EN title
RM 500,000                       <- grandPrize
11th Sep. 2026, 12:00 PM ~ 29th Sep, 2026, 12:00 PM   <- date range for the copy
```

Treat all three lines as given data. **Cross-check the date range** against the computed `startDate`/`endDate` and the market's clearing time — it is the one part that can be stale (a copied-forward brief). Report a mismatch in one line; a match needs no comment.

## Announcement title — 3 languages when there is one at all
For every activity, produce three title variants:
1. **EN** — as given by the user, or a reasonable inference from the activity name if not given (flag that it's an inference)
2. **Simplified Chinese**
3. **Market language** — PHP→`tl` (Tagalog), VND→`vi`, MMK→`my` (Burmese), MYR→`my` (Burmese — **not** Malay; see "MYR is a Burmese-speaking market" above, which supersedes the earlier `ms` instruction), BDT→`bn` (Bengali), CAD/USD→English only, no third title. If a currency has no third-language mapping, skip the third title.

⚠️ **"MY" is ambiguous as a market-code prefix**: it can mean Myanmar (currency MMK) or Malaysia (currency MYR). Never assume — check the promo copy/currency symbol used in the brief (RM = Malaysian Ringgit → MYR; K = Kyat → MMK) or ask the user to confirm before generating anything currency-dependent.

This is ONE set of 3 titles per activity, regardless of how many days the activity runs (e.g. a 21-day Daily Mission still gets exactly one set of titles, not one per day).

## HTML structure rule (and its one exception)
Only modify text content. Do not change tags, `id` attributes, other `class` names, or `style` attributes.

**Exception**: if a `class` attribute embeds a currency code (e.g. `class="txt-rate PHP"`), replace that currency code with the activity's real currency (e.g. `class="txt-rate VND"`). This is the ONLY structural change permitted. `id` values and all other classes stay untouched. System-injected `<span>` fields (e.g. `id="miniMaxPrize"`, `id="megaMaxPrize"`, `id="eventTurnover"`) must be left EMPTY — do not fill them with computed values, the backend injects them at render time.

If the source HTML template is itself malformed (e.g. missing closing tag, oddly nested `<ul>`), preserve the malformation exactly rather than silently fixing it — flag it to the user instead of unilaterally "fixing" structure.

## Game names / IDs
Game IDs in parentheses after a game name (e.g. `Alibaba (110)`) are for identification only — never write the ID into the HTML, only the name. Verify the count of games mentioned in HTML text (e.g. "8 bonus games") matches the actual number of games in the provided list, and correct the number if it doesn't match the template's leftover count.

## Dates and day counts
- Date format in HTML: **DD-MM-YYYY** (or DD-MM if year is implied by context)
- Activity day count = actual elapsed time between start and end (not naive date subtraction +1). A bracketed day count given by the user is for cross-checking only, not something to blindly trust or blindly override — recompute independently and flag any mismatch.
- Per-day hint lists (e.g. "1st day X~Y", "2nd day Y~Z" for turnover/ticket unlock schedules) must have exactly as many entries as the day count, with dates/times rewritten to the actual activity dates and the currency's clearing time — never left as template placeholder dates.

## MPS VIP Point rule
Fixed at 100 currency units = 1 MPS VIP Point, regardless of currency. E.g. PHP → "Bet ₱100 to get 1 MPS VIP Point", MMK → "K 100 လောင်းပါက...", VND → "₫ 100 K..." (never "₫ 100" — VND always takes the K suffix, see above).

### Point count in an EX / example line — divide the TURNOVER (settled)
When a skeleton's example line states a point total, compute it as **turnover ÷ 100**, i.e. `turnoverPerPoint`:

```
points = {turnoverExample} / turnoverPerPoint      # turnoverPerPoint is 100 in every stored item
```

This is just the "Bet {SYM}100 on bonus games to get 1 MPS VIP Point" line in the same block applied to the example's turnover figure — the two are consistent, not in tension.

Verified across every stored item carrying an EX line (5 of 6 agree; the 6th is the known-bad Instant Challenge template):

| Activity | EX turnover | EX points | turnover ÷ 100 |
|---|---|---|---|
| Roulette (MMK) | K 330,000 | 3,300 | 3,300 ✓ |
| Golden Egg (PHP) | ₱3,600 | 36 | 36 ✓ |
| Treasure Pick single-tier (PHP) | ₱3,900 | 39 | 39 ✓ |
| Raffle (PHP) | ₱3,900 | 39 | 39 ✓ |
| Auto Redeem single-tier (PHP) | ₱8,000 | 80 | 80 ✓ |
| Instant Challenge (PHP) | ₱100,000 | 50 | 1,000 ✗ **stale template** |

⚠️ **Do not take the Instant Challenge template's 50 as the rule.** It is the single outlier in the collection and it is wrong; the correct figure for that example is 1,000. An earlier pass through this skill read it as authoritative because only that one item was checked — when a formula is in doubt, test it against *every* item that carries an example, not the nearest template.

Terminology note: 「bonus」 in Brian's phrasing (and in the copy itself) means **bonus games** — the qualifying game pool being wagered on — not the bonus payout. "用 bonus 去除" therefore means dividing the turnover bet on bonus games.

Worked example (JILI MMK Instant Challenge): ticket base K 5,000 × 18X = K 90,000 turnover → EX line reads **K 90,000 turnover → K 5,000 bonus → 900 MPS VIP points** (90,000 ÷ 100).

## grandPrize field
`grandPrize` is **required — `insertBonusEvent` rejects an empty value** with `{"error": "grandPrize was empty"}`. Never ship a request with it blank; get the number before building, not after.

It is NOT computed from ticket values, turnover, or the prize table — it comes verbatim from the number stated in the activity's promotional copy (e.g. English announcement text saying "RM 500,000" → `grandPrize: 500000`). Always ask for or wait for the promo copy if it hasn't been provided; don't invent a round number as a placeholder.

Confirmed non-derivable: across the 14 stored template items there is no consistent relationship between `grandPrize` and the top prize amount — MMK Treasure Pick 3-tier is 300,000,000 against a 100,000 top prize (3,000×), MMK Roulette is 1,000,000,000 against 200,000 (5,000×), VND Auto Redeem 3-tier is 5,000,000 against 8,888. Do not attempt a ratio.

Reference values by market, useful only for prompting Brian — not for filling in:

| Activity | Currency | grandPrize |
|---|---|---|
| Auto Redeem 3-tier (三級自爆) | MMK | 500,000,000 |
| Treasure Pick 3-tier | MMK | 300,000,000 |
| Roulette | MMK | 1,000,000,000 |
| Golden Egg | PHP | 4,000,000 |
| Treasure Pick single-tier | PHP | 5,000,000 |
| Raffle / Auto Redeem single-tier | PHP | 10,000,000 |
| Auto Redeem 3-tier | VND | 5,000,000 |

Note the MMK Auto Redeem 3-tier value (500,000,000) sits between the two other MMK headline figures and is unrelated to that activity's own 200,000 top prize — further confirmation that this number is a marketing figure, not a derived one.

Types with no headline prize (Rebate, Instant Challenge, Daily Mission, Signup) use `1`.

## Activity ID (also produced alongside HTML — see references/activity-codes.md for the full naming scheme)
