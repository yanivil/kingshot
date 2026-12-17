# `KS_DATA` schema

`docs/index.html` renders every view from one JSON object, `KS_DATA`, found between
`/* KS_DATA:BEGIN */` and `/* KS_DATA:END */`. Replace only that block to update the dashboard.

`scripts/build_data.py` generates this block from the five account `.md` files and
`data/manual.json` (see [Where each field comes from](#where-each-field-comes-from)) and writes it
into a copy of the page, `build/index.html`. The block inside `docs/index.html` itself stays
hand-written, so the file still works when opened directly.

## General rules

- **Missing = `null`.** The page shows "Not recorded" for any `null`/absent value. Never invent a value.
  In a .md file, write a missing number as "Not recorded (reason)" or "Not shown (reason)"; the generator reads it
  as `null` even when the reason contains numbers.
- **Dates** are ISO strings `YYYY-MM-DD`. Every section carries `asOf`; heroes carry their own `asOf`.
- **Never include the Player ID.** The page has no field for it.
- **Derived values are not stored.** Level caps, assignments, power sums, conflicts, the Drill Camp
  placement plan and feature states are computed by the page from the fields below.
- Hero lists, game features, recommendations and data-health items are arrays of any length
  (the hero UI is tested for 1–60 heroes).

## Top-level keys

| Key | Type | Used by |
|---|---|---|
| `meta` | object | Header data age, "New" badges, stale checks |
| `governor` | object | Header, Overview tiles, City |
| `townCenter` | object | Overview, City, level caps, feature unlock distances |
| `resources` | object | Overview (gems), City |
| `governorGear` | object | City |
| `army` | object | Overview, Army & marches |
| `rules` | object | Level caps, Drill Camp rule text, Gen 2 note (community rules, Unverified) |
| `heroes` | array | Heroes, drawer, Drill Camp, power checks |
| `drillCamp` | object \| null | Drill Camp |
| `lineups` | object | Army & marches, Defense & Arena, hero assignments |
| `recommendations` | array | Overview Top 5, Invest |
| `features` | array | Features |
| `dataHealth` | object | Data health (plus computed checks) |
| `codes` | object \| null | Codes |

## Field reference

### `meta`
| Field | Type | Notes |
|---|---|---|
| `schemaVersion` | number | Currently `1` |
| `snapshotAsOf` | date | Date shown in the header (the newest upload date) |
| `staleAfterDays` | number | Sections more than this many days old (counted from today) are flagged "stale" in Data health; `data/manual.json` sets 3 (default 7). Undated sections are always flagged. The Drill Camp page also uses it: its reading is called older than the hero data only when it trails `snapshotAsOf` by more than this many days |
| `previousSnapshot.asOf` | date \| null | When the previous hero list was taken |
| `previousSnapshot.heroes` | string[] | Hero names in the previous snapshot; heroes not in it get a "New" badge. Empty list = no badges |
| `lockedHeroesNotInData` | number \| null | Shown as a note under the hero grid |

### `governor`
`name`, `kingdom`, `alliance`, `vip`, `power`, `powerRounded`, `kills`, `stamina{current,max}`, `serverOpened`
(`YYYY-MM-DDTHH:MMZ` or `null`), `serverDay` (worked out from `serverOpened` on the build date, the opening day
counting as Day 1; the page recomputes it live), `asOf`.
`powerRounded: true` means the game showed a rounded figure (e.g. 11.4M); the Overview tile then shows it
rounded too instead of a precise-looking 11,400,000. `power` and `kills` are the first two Overview tiles;
`kills` is also listed under Governor on the City view. `fieldAsOf{power, kills, vip, stamina}` gives each Overview
tile its own row date (the **Updated** cell), since the rows are read on different days; missing → the page uses `asOf`.

### `townCenter`
`level`, `citizens{current,max}`, `attack`, `defense`, `health`,
`perks{unlocked,total,namesVerified}`, `asOf`, `fieldAsOf{level}` (the Current Level bullet's own date, used by the
Overview tile). Perk names are intentionally not stored.

### `resources`
`bread`, `wood`, `stone`, `iron`, `gems`: each `{ "value": number, "rounded": boolean }` or `null`.
`rounded: true` means the game showed a rounded figure (e.g. 94.6M). Plus `asOf` and `fieldAsOf{bread, gems}` (each
bullet's own date; the Gems tile uses it).

### `governorGear`
`slotsTotal`, `slotsLocked` (before Governor Gear opens), `slotsEquipped` (after; pieces worn), `asOf`.

### `army`
| Field | Notes |
|---|---|
| `total`, `tier`, `injured`, `marchCapacity`, `infirmary` | Numbers / text |
| `queues{current,max}` | March queues |
| `classes[]` | `{ key, name, count, pct }`. `key` (`inf`/`cav`/`arc`) links to march `troops` keys and bar colours |
| `asOf` | Date: the newest upload date in the troop inventory and caps sections (not the march presets) |
| `fieldAsOf` | `{total, injured, marchCapacity, queues, infirmary}`: each tile's own row date (the **Updated** cell), so march capacity read from a preset screen keeps its own day. Missing → the page uses `asOf` |

### `rules`
`source`, `confidence`, `heroLevelCapByTC` (`{"20": 54, ...}`), `drillCamp` (text),
`oneMarchPerHero` (text), `gen2Heroes{serverDay}`, `skillBooks{text, source, confidence}` (how skill book
counts work; it carries its own source because the shared stock was confirmed by the account owner, while the
book names and the Lv 5 star cap come from guides read on 2026-11-05, so `source` and `confidence` name both;
shown under Skills in the hero drawer), `redeemShards{text, source, confidence}` (Redeem
shards are a shared stock per rarity, confirmed by the account owner; used by the promotion suggestion, not rendered).

### `heroes[]`
| Field | Type | Notes |
|---|---|---|
| `name` | string | Required; the key used everywhere else |
| `rarity`, `cls`, `role` | string \| null | Filter options are built from the values present |
| `generation` | number \| null | Shown as "Gen N"; also a filter |
| `level`, `stars`, `tier` | number \| null | |
| `shards` | `{have, need, to}` \| null | `to` = next step label (`"4★"`, `"T4"`); `null` shows "next step" |
| `power`, `gearPower` | number \| null | |
| `gear` | `{slots, slotsComplete?, note}` \| null | `slots` = `null` (not recorded) or `[{slot, state, quality?}]`; `state` is `"empty"`, `"plus0"` or free text such as `"+17"`. Empty and +0 slots are highlighted. `slotsComplete: true` means `slots` lists every slot (the drawer then says "All slots recorded."); absent or `false` means only some slots are listed ("Other slots: Not recorded.") |
| `widget` | `{unlocked, name, level}` \| null | |
| `skills` | array \| null | `{name, status, level?, count?, all?, needs?, effect?, note?, confidence?}`; `status` is `capped`, `upgradeable`, `progress` or `locked` |
| `notes` | string[] | Shown in the drawer |
| `asOf` | date | |

### `drillCamp`
`asOf`, `instructors[{hero, level}]`, `slotsTotal`, `slotsOpen` (unlocked slots, filled or empty), `slotted`
(string[]), `lockedSlots[{slot, requirement, tcLevel, note}]`, `testHero`. Empty slots = `slotsOpen` − filled; locked
slots = `slotsTotal` − `slotsOpen` (never counting fewer unlocked slots than filled ones).

### `lineups`
| Field | Notes |
|---|---|
| `marches[]` | `{name, purpose, heroes[{hero, lead?}], troops{inf,cav,arc}, ratioPct{inf,cav,arc}, capacity, alternativeTo: string[], power, asOf}`. `capacity`: this preset's own troop capacity (null when not recorded; the page then falls back to `army.marchCapacity`). `alternativeTo`: tags of presets this one takes turns with; heroes they share are shown as "Shared on purpose", not as a setup conflict |
| `arena.attack`, `arena.defense` | `{power, front: string[], back: string[], asOf}` |
| `guardStation` | `{heroes: string[], power, powerRounded, status, defense, defenseMax, heroesLocked, asOf}` \| null. `heroesLocked`: `true` when "Garrisoned heroes cannot be deployed" is ticked, `false` when unticked (the guards can leave on marches), `null` when not recorded |
| `barricades[]` | `{name, level, maxed, power, powerRounded, heroes: string[], asOf}` |
| `asOf` | Date: the oldest of the parts' dates. Data age does not use it: it has one row each for marches, Arena attack, Arena defense, and Barricades with the Guard Station |

Each part's `asOf` is the newest upload date in its own section. The page dates each Arena panel by its squad,
the March presets and Barricades panels by their newest part, and marks a card that is older than its panel
with its own "as of" date. Missing part dates fall back to `lineups.asOf`.

### `recommendations[]`
| Field | Notes |
|---|---|
| `id` | Unique string |
| `priority` | Lower = higher. Moves with `ready: false` rank after every ready move, whatever their priority; the first five ready moves feed "Top 5 moves now" |
| `ready` | Optional boolean, default `true`. `false` = the move can't be done with the stock the account has (shards, books) or depends on a value not read yet; it stays out of the Top 5 and Invest marks it "Not yet". The generator warns when it is not a boolean |
| `waitingFor` | Required when `ready` is `false`: what is missing, e.g. "Amane needs 20 more shards (20 / 40); you have 4 Epic Redeem shards (5 Nov)". Shown first on the Invest card as "Needs". The generator warns when it is missing or blank |
| `type` | Invest group heading (groups are built from the values present) |
| `what` | Required. The card title: the suggestion itself, short (the build warns above 60 characters) |
| `summary` | One or two short sentences: the reason shown on the card (the build warns above 200 characters or when it is not text). Without it the page shows `why` instead |
| `why` | Required. The full reasoning, shown under the card's Details fold when a `summary` exists |
| `cost` | Text or `null` ("Not known") |
| `confidence` | Array of `"Verified"`, `"Inferred"`, `"Unverified"` |
| `heroes` | Hero names (clickable, also the Invest hero filter) |
| `evidence` | Strings citing the source data |
| `note` | Optional caveat |
| `steps` | Optional. Strings, one in-game action each; shown as a numbered list under Details on Invest |
| `changes` | Optional. `[{where, before: string[], after: string[], note?}]` or, for grouped line-ups such as the Arena, `[{where, rows: [{label, before, after}], note?}]` (e.g. `Front` / `Back`, or `Heroes` / `Troops` for a march formation spelled out like the Deploy screen; the Top 5 puts each group on its own line). The end state of each line-up, gear set or slot group the move touches. Cards show the suggestion first, then what is there now: the Overview Top 5 shows a Suggested line (new entries in bold) and a Now line under `where` (`Front … · Back …` for rows); Invest shows Suggested (joining entries highlighted) above Now (leaving entries struck out), as a Suggested / Now table when there are rows. An empty `before` shows "Empty". The generator warns on a malformed entry or a hero name not in `hero.md` |

### `features[]`
`{name, unlock, state, hasData, source, section?, asOf, note}`.
`unlock` is `{type:"tc", level}`, `{type:"serverDay", day}` or `null`.
`state` (`"Active"`, `"Locked"`, `"Coming soon"`, `"Unknown"`) wins when set; when `null`, the page
computes it from `unlock` and labels it "(by rule)", or shows "Unknown".
When `source` names one of the five .md files, the generator sets `asOf` to that file's newest upload date
(the typed `asOf` is only kept for features with no such source). An optional `section` (a heading pattern, e.g.
`"^Wall Guard"`) narrows this to the newest date in that section, for files whose parts are read on different
days; a pattern that matches no heading keeps the file date and the generator warns.

### `dataHealth`
`conflicts[{area, title, detail}]` and `missing[{area, title}]`. The page adds computed items:
lineup power vs. sum of hero powers (>1% difference; a short figure such as "1.3M" is cut to one decimal, not rounded, so it means 1,300,000 up to but not including 1,400,000 and only a sum outside that range is flagged; seen on 22 Oct, when Barricade 2 showed 1.3M for heroes adding up to 1,358,960; an Arena lineup that is already stale is only listed as stale, not as a conflict), Drill Camp level vs. hero level, per-field gaps
across the roster, and stale or undated sections.

### `codes`
`asOf`, `active[{code}]`, `expired[{code, redeemed, missed?}]`, `expiredTotal`.

Each code is in exactly one list; the list is its state (Active = still to redeem, Expired = done with: redeemed on
this account, or old). The account owner's rule (2026-11-05): every redeemed code goes to Expired with a ✓ in the
Expired table's **Redeemed** column, which gives `expired[].redeemed: true` (an empty cell or no column gives `false`;
✓, ✔, V and Yes are accepted, any other text warns). A cross (✗, ✘ or X; the owner's "X", 2026-11-18) means missed:
the code expired before it was redeemed on this account, found by trying it in the game; it gives `redeemed: false` and
`missed: true` (the key is left out otherwise, so an empty cell still means "not checked"). The page shows ✓ or ✗ on
those codes and counts both in the lede and the Expired panel heading. The build warns when a code appears in two
lists.

Codes found by the automated gift-code check (`scripts/check_gift_codes.py`) reach `active` through a pull request
that adds them to the Active table as ordinary rows: `` | `CODE` | Not recorded | Unverified: found by the automated
gift-code check on 18 Nov, listed on 2 trackers (a, b); not tried in the game yet | 2026-11-18 | ``. The build reads
only the code, so they show under "To redeem" like any other Active code once the pull request is merged; "unverified"
is in the row's note, not in `KS_DATA` (since 2026-11-18).

There is no `redeemed` list any more. Rows left under an old "Redeemed Codes" heading in `codes.md` are added to
`expired` with `redeemed: true`, each with a warning; the page does the same with a `redeemed` list in older data.

History: until the morning of 2026-11-05 every row carried `redeemed` (from a `[x]` / `[ ]` column) and the page laid
per-browser marks over it that a viewer could toggle. The toggles were removed because redeemed is a fact about the
account, not a browser; the same day the read-only ✓ came back for Expired rows, set only in `codes.md`, and the
separate Redeemed list was folded into Expired.

## Where each field comes from

`scripts/build_data.py` builds `KS_DATA` from five Markdown files plus one hand-edited JSON file.
Rows are found by their **exact bold label**: renaming a label in a `.md` file turns that field
into `null` and prints a warning.

### Dates (`as_of` front matter)

Each `.md` file starts with the date its values were read in the game:

```
---
as_of: 2026-10-21
---
```

It is now only a fallback. A section's `asOf` is the newest per-value upload date (the **Updated** table
column and `_(YYYY-MM-DD)_` after other values) in it: for a hero, its roster row plus its
"In-Depth Hero Profile" section; for the army, the troop inventory and caps sections of troops.md (each tile
also gets its own row's date); for each march preset, Arena squad and barricade, its own section; for every
other section, the whole file. With no upload date, the
front-matter date is used; with neither, `null` (the page flags the section as undated) and a warning.

The upload dates are removed before values are parsed, so they can never be read as a value.
An upload date means "last seen in game": it moves forward when a screenshot re-confirms a value, not only
when the value changes (see README "Update dates").

### Field sources

| `KS_DATA` | Source | Rule |
|---|---|---|
| `meta.schemaVersion` | script | Constant `1` |
| `meta.snapshotAsOf` | upload dates | Newest date of the five files |
| `meta.staleAfterDays`, `meta.previousSnapshot`, `meta.lockedHeroesNotInData` | `data/manual.json` | |
| `governor` | profile.md, "Governor Identity" table | Governor Name (optional row, not stored today, so `name` is `null` and the header shows "Governor: Not recorded"), Kingdom / Server, Alliance, VIP Level, Overall Account Power, Total Combat Kills, Stamina (`a / b`), Kingdom Opened (optional row, `YYYY-MM-DD HH:MM UTC`, from the kingshotmastery.com Server Timeline) giving `serverOpened` and `serverDay`; without it both are `null` |
| `townCenter` | profile.md, "Town Center (TC)" section | Current Level, Citizens / Workforce Capacity, the Attack / Defense / Health table; perks from the heading `(6 / 7 Unlocked)`, checked against the perk table. `perks.namesVerified` comes from `data/manual.json` |
| `resources` | profile.md | Stored Food (Bread), Free Gems, and (since 2026-11-18, optional: no bullet gives `null` without a warning) Stored Wood, Stored Stone, Stored Iron. A K/M/B suffix (`94.6M`) means `rounded: true` |
| `governorGear` | profile.md, "Governor Gear" row | `6 / 6 Locked` = 6 locked of 6 slots (`slotsLocked`); `3 / 6 Equipped` = 3 pieces worn of 6 (`slotsEquipped`); `asOf` is the row's date. The pieces are listed in profile.md's "Governor Gear" table |
| `army` | troops.md | `Tier VIII (Elite)` → `"T8 Elite"` (`Tier VII (Brave)` → `"T7 Brave"` before 5 Nov); inventory table (Infantry → `inf`, Cavalry → `cav`, Marksmen → `arc` "Archers"); the "Total Military Force" row gives total and injured; the caps table gives march capacity, queues and infirmary |
| `rules` | `data/manual.json` | Community rules (Unverified) |
| `heroes[]` | hero.md | See below |
| `drillCamp` | `data/manual.json` | |
| `lineups.marches` | troops.md, "Formation N: Purpose (`Tag`)" sections | Heroes (`Lead` marks the lead), deployed counts, ratios, power. `Total Troops` `52,547 / 95,540` → `capacity` 95540. An optional `Alternative to` bullet → the backticked tags in it (`` `Ter` `` → `["Ter"]`), else `[]`. lineups.md's preset table is only a cross-check |
| `lineups.arena` | lineups.md | "… Squad Power"; `Frontline` rows → `front`, `Backline` rows → `back` |
| `lineups.barricades` | lineups.md, "Barricade N" sections | `Level 10 (MAX)` → level 10, `maxed: true`; Combined Hero Power (`1.4M` → rounded) |
| `lineups.guardStation` | lineups.md, "Guard Station" section | Combined Hero Power (`2.0M` → rounded); Status `Intact, City Defense 15,000 / 15,000` → `status` "Intact", `defense` 15000, `defenseMax` 15000; Guards Locked `Yes` / `No` → `heroesLocked` (other text → `null` with a warning); the `Slot` / `Hero` table → `heroes`. No section → `null` |
| `lineups.asOf` | upload dates | Oldest of the march, Arena squad, barricade and Guard Station dates (each the newest stamp in its own section) |
| `recommendations`, `features`, `dataHealth` | `data/manual.json` | |
| `codes` | codes.md | The `Gift Code` column of the "Active Codes" and "Expired Codes" tables (an empty table is fine; leftover "Redeemed Codes" rows count as Expired with ✓ and warn); `expired[].redeemed` and `expired[].missed` from the Expired table's `Redeemed` column (✓, ✗ or empty); `expiredTotal` = number of expired rows |

### Hero rules (hero.md)

- **List and order:** the "Active Hero Roster" table. Details come from each
  "In-Depth Hero Profile: Name" section; where both give a value (rarity, level, stars), the profile wins
  and a warning is printed. The "Heroes Not Yet Recruited" table is for reference only and is not read.
- **name:** a bracketed alias is dropped (`Jabel (Jable)` → `Jabel`).
- **rarity:** `SSR / Mythic` → `Mythic`, `Rare (Blue)` → `Rare`. **generation:** `(Generation N)` in the
  profile's Rarity line. **role:** the bold label in the roster's role column (`**Core Carry:** …` → `Core Carry`).
- **shards:** `(Shards: have / need to X)`. `to` comes from X (`4-Star promotion` → `4★`,
  `Tier 5 promotion` → `T5`); when X is only "next promotion", from the preview heading
  (`… ➔ Tier 4` → `T4`); otherwise `null`.
- **gear.slots:** every row of the gear table (or the gear bullets): Helmet, Gauntlets → Gloves,
  Armor → Chest, Boots. `Base (+0)` → `plus0`, `None Equipped` → `empty`, otherwise the level (`+17`);
  `quality` from the rarity column; `slotsComplete: true`.
- **widget:** the "Exclusive Widget" line. `Unlocked (…)` gives `name: null` (the brackets describe the
  icon); `Locked — Name (…)` gives `unlocked: false` with that name; no line gives `widget: null`.
- **skills:** one entry per row of every skill table. `Capped at …` → `capped` (`needs` from
  "Requires N-Star"); `In Progress (a/b …)` → `progress` (shown as "Needs books") with note
  `a in stock / b needed · Books · read D Mon` (the date from the row's Updated column, left out when the
  row has none; `a` is the shared stock of that book type, see `rules.skillBooks`), or `upgradeable` with
  `confidence: "Inferred"` when a ≥ b; `Locked` → `locked` (`needs` from "Unlocks at N-Star").
  Effect text is not copied.
- **gear.note, notes:** from `data/manual.json` → `heroes.<Name>.gearNote` / `notes`.

### `data/manual.json`

- Top-level keys use the `KS_DATA` names; `heroes` is keyed by hero name. Keys starting with `_` are ignored.
- It can only fill fields the `.md` files leave empty. Setting a field the `.md` files already
  provide stops the build, so every value has one home.

### Warnings and errors

- **Warning** (the build continues, the value is `null`): missing label, missing date, unknown
  skill status, roster/profile disagreement. Shown as annotations on the GitHub Actions run.
- **Error** (nothing is written): a missing `.md` file, no hero roster table, invalid `data/manual.json`,
  a manual/parsed collision, not exactly one `KS_DATA` block in the template, or the Player ID appearing
  anywhere in the output. The Player ID check runs only if profile.md has a "Player ID" row; the
  repository no longer stores the ID, so today there is nothing it could leak.
