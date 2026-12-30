# What Claude has learned

This file collects what Claude learned about the game, the server timeline website and the owner's phone while it read
and played Kingshot for the owner since 17 Nov 2026. The data values themselves live in the data files
(`profile.md`, `hero.md`, `lineups.md`, `troops.md`, `codes.md`, `data/manual.json`). This file explains how things
work and where to find them. Labels follow `CLAUDE.md`:

- **Verified:** seen on a game screen.
- **Inferred:** worked out from screens.
- **Unverified:** from the website or a guide.

Add to this file when something new is learned, and correct it when the game shows otherwise.

## 1. The server timeline website

- **Link:** https://kingshotmastery.com/tools/server-timeline?kingdom_num=2508#result. The owner asked for it to be used
  whenever possible (20 Nov).
- **How to read it:** use the built-in browser's `get_page_text`. The page needs no sign-in.
- **What it shows:** the kingdom's day, its open date and the tracked unlocks reached. It also shows the next unlock, the
  events of the next 7 days and the whole list of future unlocks with dates.
- **Where it is recorded:** the "Kingdom Opened" row and the "Server timeline" table in `profile.md`. The dashboard works out
  the server day from the open date.

### How the site counts days

- **Open date:** Kingdom 2508 opened on Sep 20, 2026 at 14:45 UTC. On 20 and 21 Nov the site showed 11 of 32 tracked unlocks reached.
- **Day count:** the site showed Day 62 on 20 Nov and Day 63 on 21 Nov (UTC). That is the days since opening plus one, so
  the opening day counts as Day 1.
  - The site's own FAQ says "Day 0" is the open date. The dashboard follows the number the site displays
    (`server_day` in `scripts/build_data.py`).
- **Two lists that disagree:** the site has a generic day list at the bottom of the page and a timeline for this kingdom.
  - For Kingdom 2508 the timeline is 7 days earlier than the generic list:

    | Unlock | Generic list | Timeline for 2508 |
    | :--- | :---: | :---: |
    | Gen 3 heroes and the Master Academy | Day 113 | Day 106 |
    | Cassia | Day 155 | Day 148 |
    | Gen 4 | Day 197 | Day 190 |
    | War Academy | Day 225 | Day 218 |
    | Gen 5 | Day 281 | Day 274 |
    | Olander and Catherine | Day 365 | Day 358 |

  - The site gives no reason for the difference (the offset is inferred by comparing the two lists).
  - Use the kingdom's timeline. Generation 2 heroes are only in the generic list, at Day 50.
- **Bot check:** the site can show a security check instead of the page. Do not try to get past it: show the browser pane and
  ask the owner to pass it (done on 17 Dec). Each page can ask again.
- **Event Calendar:** https://kingshotmastery.com/tools/event-calendar?k=2508 lists the events of two weeks, KvK included. The timeline
  shows only the first KvK.
- **Accuracy:** the site says fixed unlocks are accurate to within 1–2 days and that event dates can shift. Check the
  game's Event Center before spending anything.

### Timeline for Kingdom 2508 (read 21 Nov 2026, the same dates on 17 Dec, Unverified)

| Day | Date (UTC) | Unlock | The site's advice |
| :---: | :--- | :--- | :--- |
| 48–52 | 6–10 Nov 2026 | King's Castle, first Castle Battle (reached) | |
| 55 | 13 Nov 2026 | Generation 1 Pets (reached) | |
| 59–69 | 17–27 Nov 2026 | Age of Truegold begins: Truegold research needs Town Center 30 (this account is at 23) | Push Town Center 30 |
| 70–79 | 28 Nov – 7 Dec 2026 | **First Kingdom of Power (KvK)**: matchmaking to the end of the event; a matchmaking bye can delay the first battle | Save speedups, Truegold, hero shards, pet materials and gear upgrades |
| 72 | 30 Nov 2026 | Generation 2 Pets: Cheetah and Moose in the Beast Cage | Hold pet food and upgrade materials |
| 106 | 4 Jan 2027 | Generation 3 Heroes and Pets (Lion, Grizzly Bear; the Lion makes Truegold and Forgehammers); Master Academy with Valora, Pan and Roman | Stockpile gems and pet food |
| 148 | 15 Feb 2027 | Truegold Level 5 and the Truegold Crucible; Cassia (4th Master) | |
| 190 | 29 Mar 2027 | Generation 4 Heroes and Pets (Giant Rhino, Mighty Bison); Wilson and Guinevere | Save gems a few weeks ahead |
| 218 | 26 Apr 2027 | War Academy (needs Town Center 30; T11 troop research) | Town Center 30 ready |
| 274 | 21 Jun 2027 | Generation 5 Heroes and Pets (Great Moose, Alpha Black Panther); Aena and Isnor | |
| 316 | 2 Aug 2027 | Truegold Level 8 and Tempered Truegold | |
| 358 | 13 Sep 2027 | Generation 6 Heroes and Pets (Regal White Lion, Ironclad War Elephant); Olander and Catherine | |
| 442 | 6 Dec 2027 | Generation 7 Heroes and the Ironclad War Bear | |
| 484 | 17 Jan 2028 | Advanced Truegold Research | |
| 533 | 5 Mar 2028 | Generation 8 Heroes (Diego, Liz, Luna) | |
| 617 | 28 May 2028 | Generation 9 Heroes; Governor Gear Infusion | |
| 652 | 3 Jul 2028 | Truegold Level 9–10 | |

The site's "next 7 days" list on 21 Nov included:

- Alliance Championship and Hall of Governors, both ending on 22 Nov.
- Hero Rally, ending on 29 Nov.
- All Out on 20–21 Nov, and again on 27–28 Nov.
- Alliance Championship again, 23–29 Nov.
- Sanctuary Battle, 24–27 Nov.
- Desert Trial, 25–27 Nov.

Viking Vengeance (24–26 Nov) and "Defeat nearby beasts" (24–25 Nov) were in the 20 Nov list but not in the 21 Nov one.

The site has other tools that have not been used yet: a KvK Tracker, an Event Overlap Planner, a VIP calculator and a Hero Ascension calculator.

## 2. Game rules seen on the screens

### Heroes

- **Level cap:** a hero's level is capped by the Town Center. At Town Center 23 the cap is Lv 69: Jabel's screen says her
  next level needs Town Center 24. Community tables give Lv 74 at Town Center 24 (Unverified; see `data/manual.json`
  rules).
- **Drill Camp:**
  - Heroes in a Drill Camp slot auto-level to the lowest of the five instructors (the "Level Minimum").
  - Their own screen says "You cannot level up a hero within a Drill Camp!", so Hero XP only matters for the instructors and
    the heroes outside the camp.
  - Slot 10 needs Town Center 25.
- **Shared stocks:** skill books and Redeem shards are one shared stock per rarity (Epic, Mythic, Rare).
- **Town Center 24** caps heroes at Lv 74: Jabel's, Diana's and Quinn's screens say the next level needs Town Center 25
  (17 Dec). One level from 73 to 74 costs 1.1M Hero XP.
- **Leaving the Drill Camp:** a hero taken out of a slot goes back to their own level (Fahd, Lv 73 to Lv 1, when Zoe took
  his slot; seen on 17 Dec). The slot then stays locked for 24 hours (30 Dec: 8 h 53 min left at 06:16 UTC, Seth left it at about 15:10 on 29 Dec).
- **Stars:** each star has six petals; a lit petal is one tier (17 Dec).
- **Skill caps:** a skill's level is capped at the hero's stars plus one. Lv 5 needs 4 stars (guide).

### Marches and presets

- **March size:** a preset's march size is a base plus its heroes' Troop Capacity.
  - The base was 56,600 on 20 Nov. It rose by 1,000 when the research total Troops Deployment Capacity went from +7,100 to
    +8,100 (inferred; the numbers match exactly).
  - The gathering presets sent 55% of their capacity until 17 Dec, when the squads replaced them.
- **One march per hero:** a hero can be in only one march at a time (community rule). `Te1` and `Go2` have the same
  heroes, so only one of them can go out; troops.md marks `Go2` "Alternative to: `Te1`".
- **One hero of each type:** a squad takes one Infantry, one Cavalry and one Archer hero (seen on the Select Heroes list, 17 Dec). Check the
  type before suggesting a swap: on 29 Dec a card put Hilde beside Fahd, both Cavalry, and had to be corrected.
- **Saving a squad:** changing a hero resets the troops to a third each. A troop number is typed in its box and is cut to the room
  left, so lower the other types first. Save → choose the tab → name (1–3 letters or numbers) → quantity or ratio → Confirm.
  Only when the owner asks.
- **Fill the marches:** the owner wants squads at full capacity, not smaller ones kept for running four in parallel (17 Dec).
- **Squads in pairs** (owner, 17 Dec): the owner wants Terror 1 and 2, Beast 1 and 2 and Governor 1 and 2, to send in parallel.
  One Terror or Governor squad and both Beast squads fit at full size; two Terror or Governor squads use 99,710 of the Infantry.
- **Gathering needs one hero:** only the matching hero's skill speeds it up; the others add unused capacity (inferred, 17 Dec).
  The owner does not want iron and stone squads (17 Dec).

### Arena, Barricades and Guard Station

- **Arena challenges:**
  - **Challenge** opens the Challenge List.
  - With "Daily challenges: 0", its swords buttons are grey and the Squad Settings screen does not open. The attack squad can then
    be read from a replay in Arena → **History**, which shows both squads.
  - Leaving a replay early: pause, then **Retreat**, then **Exit**. It uses no challenge (25 Dec).
  - With a challenge left, Squad Settings shows the squad and its power. On 21 Nov the owner sent that screen: 3,682,672,
    exactly the sum of the five heroes' powers.
  - **Fight** starts a battle. Only the owner presses it.
- **Finding the Arena:** it is the round building with a crown, right of the troop camps. In History a shield marks a defense and crossed swords
  your own attack; the camera button plays the replay, then **Exit** (17 Dec).
- **Arena lineups (guide, 6 Dec, Unverified):** two in front, three behind; only Conquest skills count. Generation 2 without spending: Howard and
  Zoe in front, Marlin, Jabel and Chenko behind ([Arena guide](https://kingshotmastery.com/guides/kingshot-arena-guide)).
- **Squad power:** an Arena squad's power, attack or defense, is exactly the sum of its heroes' powers.
- **Barricades:**
  - They fight only in Rebel Invasions: "Assigned hero will fight alongside the governor in Rebel Invasion."
  - Barricade 1 is the wall gate right of the Town Center. Barricade 2 is the gate below the Arena and the Guard Station.
  - The gate by the cliff is not a Barricade. The city map names each Barricade when its labels show, with its level (10) below.
- **Guard Station:** it defends the city. Its box "Garrisoned heroes cannot be deployed" decides whether its heroes can
  march: unticked on 23 and 25 Dec, **ticked on 30 Dec**, on purpose ("Yes, leave it", owner). While ticked, the squad the game proposes for a rally leaves them out (30 Dec);
  it proposes the strongest free heroes, and the second one, Zoe, Diana and Chenko, showed 44.2M against 38.1M for `Te2`. The game's own Auto-joining can send
  more marches at the same time (inferred: two joined without a tap), so four marches can leave few troops at home, so read it on every full reading. The box is in Guard Station → City Defense, right under the three hero cards (23 Dec).
- **Garrison (guide, 11 Dec, Unverified):** no fixed ratio; 60 / 15 / 25 or 70 / 10 / 20 are starting points. Defender widgets count there, rally
  widgets do not ([garrison guide](https://heaven-guardian.com/kingshot-garrison-guide/)).
- **Troop balance (23 Dec, inferred):** the army is 37 / 31 / 31, while attacks use 50 / 20 / 30. Infantry limits how many attack marches can go
  out (two full ones); Cavalry is the surplus. Training speedups go to Archers or Infantry, not Cavalry.

### Resources, rallies and other screens

- **Backpack Overview:** "In stock" is the city's storage plus the resource items in the backpack. The amount stored in
  the city is stock minus items; for bread this matched the top bar.
- **Rallies:**
  - The red skull on the city screen counts the open rallies.
  - A rally whose troops are at the maximum, or that is already marching, cannot be joined.
  - The game's "Auto-joining…" timer does not work well (owner, 20 Nov).
- **Troop losses:** between 18 and 20 Nov, Infantry fell by 1,446 while kills rose by 28,816. The loss is inferred to come
  from the rallies.
- **Alliance help hand:** it disappears within seconds of showing. When another member helps first, a tap on the spot
  opens the alliance chat instead; the chat shows a handshake button on the right that helps (owner and screens, 21 Nov).
  Pressing the **Embassy** building never opens the chat when the icon has gone (owner, 21 Nov). The watcher presses the
  chat's handshake and closes the chat with the X.
- **Hero Recruitment:**
  - The building is the golden one with a red carpet.
  - A white key bubble above it means keys are waiting. The keys show at the top of the screen: silver for Advanced, gold for Epic.
  - On 20 Nov, 2 silver keys gave "Recruit 2 times".
- **Strongest Governor:** the list icon beside the stage name shows what scores. Stage 4, Combat Training: 23 points for
  each Lv. 8 troop trained, 30 for Lv. 9, 39 for Lv. 10 (17 Dec).
- **Officer Project** (23–24 Dec, again from 27 Dec): 17 points for each Lv. 8 troop trained, 22 for Lv. 9, 30 for Lv. 10; a promotion scores
  the difference; 6,000 for a Forgehammer, 12,000 for a Widget, 70 for each point of Governor Charm score. A guide says the one that
  begins on a Sunday counts Charm Designs and Governor Gear instead ([event page](https://kingshotmastery.com/events/officer-project-event), Unverified).
- **Training:** one Tier 8 troop takes 40 seconds with the bonuses of 23 Dec (113 without); a full batch in the Stable is 605. A camp cannot
  train while it is being upgraded.
- **Calendar:** a tap on an event's bar shows its name and exact dates; swipe the tab row right to reach Calendar (23 Dec).
- **Mail:** inside an opened battle report, the spot of **Read & Claim All** is the **Share** button.
- **Alliance tech:** the tech with the thumbs-up changes place. On 20 Nov it was at (374, 765), not (374, 850).
- **Gift codes:**
  - Avatar → Settings → Gift Code. The screen keeps no history.
  - An expired code says "Cannot be redeemed outside of redemption period!" (HELLOWORLD25, 20 Nov).
  - The answer shows for only about a second: take several quick screenshots right after Redeem (23 Dec). The box can close by
    itself, so look before tapping its X: behind it is Privacy Policy, which opens the browser.
  - "Redemption limit reached!" or "Redeemed" with no rewards: presumably already used on this account (inferred;
    5 of the 9 codes tried on 30 Nov). "Gift Code not found!": not a code (THANKS, 30 Nov).
  - Codes live only a few days: of the 9 codes found from 21 to 27 Nov, none gave rewards on 30 Nov. Since 2 Dec
    the check runs twice a day and merges its own pull request, and task 15 tries codes without asking.
- **Quit game:** Back on the city screen opens "Quit game?". Press **Cancel**.

## 2b. What guides advise (read 17 Dec 2026, Unverified)

- **March ratios** (Infantry / Cavalry / Archers): 50 / 20 / 30 for attacks on players and Terror rallies, 60 / 20 / 20 for
  defense ([troop setup](https://kingshotguides.com/guide/kingshot-troop-setup-guide-best-formations-for-every-event/), Aug 2025);
  Bear Hunt 10 / 20 / 70 in Generation 2, 0 / 20 / 80 when joining
  ([Bear guide](https://kingshotguide.org/guide/kingshot-bear-event-guide-2026), Mar 2026).
- **Joining a rally:** only the first hero's top-right skill counts, so a damage hero goes first; Helga and Diana are not for it
  (same Bear guide). That guide calls Jabel top tier, but Jabel's top skill, Rally Flag, only cuts damage taken: see 2c.
- **Zoe:** Charisma, then Infinite Arsenal for marches; Agony Rush first for the Arena; front row; 4 stars is the goal
  ([Zoe guide](https://heaven-guardian.com/kingshot-zoe-guide-skills-gear-strategies/), Dec 2026).
- **Governor Gear:** Infantry, Archers, Cavalry, kept even; three pieces of a tier give a Defense bonus, six an Attack bonus
  ([gear guide](https://heaven-guardian.com/kingshot-governor-gear-guide-crafting-upgrading/), Dec 2026). Charms unlock at Town Center 25.
- **Gems:** Roulette (1,500 a spin) and VIP time only; save for Petra in Generation 3
  ([low-spender guide](https://kingshotguides.com/guide/complete-f2p-and-low-spender-guide-for-kingshot/), Oct 2025).
- **Pets:** one guide raises the Cheetah until the Lion unlocks; another names the Moose at Lv 15 as the Lion's requirement
  ([upgrade order](https://www.kingshotguide.com/id/guides/kingshot-pet-upgrade-order-guide), Nov 2026). Advance costs: Cheetah and Moose at
  Lv 40, 100 Growth Manuals and 20 Nutrient Potions; Bison and Lynx at Lv 50, 130, 30 and 10 Promotion Medallions
  ([pet database](https://kingshotguide.org/data-center/kingshot-pets-database/cheetah)).
- **Governor Gear costs:** Uncommon 1-Star to Rare, 7,000 Satin and 70 Gilded Threads ([table](https://kingshot.net/database/governor-gear);
  its power and bonus match the game's).
- **Where to read it in the game:** paw icon on the city screen → Beast Cage → Pet List (never Use, Advance, Upgrade or Refine); all
  shards, books and materials are in Backpack → Other (tap an item for its name, never Use).

## 2c. Advice from an experienced player and the KvK guide (17 Dec 2026, Unverified)

An experienced player in the same kingdom answered the owner's questions. The name is not recorded.

- **Goal:** Tier 9 and Tier 10 troops matter more than research. By guides, T9 needs a camp and the Town Center at Lv 26, T10 at Lv 30
  ([Barracks table](https://kingshotguide.org/buildings/barracks)).
- **Speedups:** in other events use only what reaches the first rewards; save the rest for KvK preparation. Construction speedups for
  better troops are fine, with some kept for day 1. Training speedups: Archers first.
- **Order for gear, charms and Hero XP:** Archers, then Infantry, then Cavalry, on the three heroes used in rallies. Do not spread. A
  player who mostly joins rallies gains most from Archers, through Bear Hunt rewards.
- **Governor Gear:** three pieces of a tier give Defense, six give Attack (the guides agree).
- **Hero gear:** Archer helmet and boots for Bear Hunt; Infantry chest and gloves for the Arena and attacks on players.
- **Joining a rally:** only the hero in the first slot counts. Attack: Chenko, Amane, Yeonwoo, Amadeus, Hilde. Defending a building:
  Saul, Howard, Gordon, Hilde. Of these the account does not have Amadeus; Hilde was recruited by 23 Dec (Lv 1, 1-Star).
- **Ratios:** 50 / 20 / 30 is the good standard. Bear Hunt: 1,000 Infantry, 5,000 Cavalry, the rest Archers.
- **Best attack heroes now:** Marlin, Amadeus and Hilde; only Hilde is recruited (by 23 Dec).
- **Gems:** Petra, for an account that does not defend buildings often.
- **Infantry die more often**, so keep extra once the rallies have enough Archers.

What scores in KvK preparation ([KvK prep guide](https://kingshotmastery.com/guides/kingshot-kvk-prep-guide), 23 Nov 2026):

| Day | Date | Personal chests (points) | Best used that day |
| :---: | :--- | :--- | :--- |
| 1 | 28 Dec | 30,000 / 100,000 / 200,000 | Construction speedups (30 a minute), Truegold, charms (70 for each point of score), Intel Missions (6,000) |
| 2 | 29 Dec | 40,000 / 120,000 / 270,000 | A hero's own shards (Mythic 3,040, Epic 1,220; general shards do not count), Roulette spins (8,000), research speedups, gathering |
| 3 | 30 Dec | 80,000 / 150,000 / 300,000 | Taming Marks (Advanced 15,000, Common 1,150), pet advancement, charms, shards, Intel Missions |
| 4 | 31 Dec | 80,000 / 150,000 / 300,000 | Troops (35 for each T8, 45 for each T9), training speedups, charms, gathering |
| 5 | 1 Jan | 40,000 / 130,000 / 250,000 | Governor Gear (36 for each point of score), Forgehammers (4,000), Widgets (8,000), Mithril (40,000), speedups, Intel Missions |

- **Charms are worth the most** (worked out, inferred). By the [cost table](https://kingshotguide.org/data-center/governor-charm-kingshot)
  Lv 1 costs 5 Charm Guides and 5 Charm Designs, Lv 2 40 and 15, Lv 3 60 and 40; by the
  [score table](https://www.kingshotguide.org/guide/kingshot-kvk-event) they add 625, 1,250 and 3,125 score, at 70 points each. So a
  first-level charm gives 43,750 points for 5 and 5, and all 18 cost only 90 and 90. Charms open at Town Center 25.
  By 23 Dec all 18 were placed here, before KvK (8 at Lv 2). The stock fell by about what the cost table says. In the game a Lv 1 charm gives
  205,700 power and +9% Lethality and Health, a Lv 2 charm 288,000 and +12%. The next Lv 2 needs 40 Guides and 15 Designs: 87,500 points.
- **Forgehammers:** a mastery level costs 10 times its number, so Lv 4 costs 40 ([table](https://kingshotdata.com/?p=121)). **Widgets:** +1 costs 5
  pieces, +2 10, +3 15; +2 opens the march skill ([widget guide](https://heaven-guardian.com/kingshot-widgets-guide/)). Both read 23 Dec, Unverified.
- **Read in the game on 30 Dec (Verified):** the point lists of days 3, 4 and 5 are in `profile.md` ("KvK preparation: what scores"). They
  correct the table above: Forgehammers, Widgets and Mithril score on day 4 too, and Taming Marks and Truegold on day 5 too. Find them in Events →
  Kingdom of Power → Sub-phase Target: tap a day's number, or the list button beside the running day.
- **Intel Missions:** leave the 16:00 UTC batch of the day before days 1, 3 and 5, and do it after the reset.

## 2d. Mystic Trial (21 Dec 2026)

The alliance shared a ratio for each room on 21 Dec, and the guides give the same ones
([Mystic Trial guide](https://www.kingshotmastery.com/guides/mystic-trial), 31 Oct 2026;
[zone table](https://www.kingshotguide.com/en/database/mystic-trial-zone-formations), Aug 2026). Unverified.

| Room | Open (UTC) | What it tests | Infantry / Cavalry / Archers | Heroes |
| :--- | :--- | :--- | :---: | :--- |
| Coliseum | Mon–Tue | Heroes, hero gear, widgets | 50 / 10 / 40 | Chosen |
| Forest of Life | Wed–Thu | Pets | 50 / 15 / 35 | Not used |
| Crystal Cave | Wed–Thu | Governor Charms | 60 / 20 / 20 | Not used |
| Knowledge Nexus | Fri–Sat | Research | 50 / 20 / 30 | Not used |
| Molten Fort | Fri–Sat | Governor Gear | 60 / 15 / 25 | Not used |
| Radiant Spire | Sun | Everything | 50 / 15 / 35 | Chosen |

- **Troops:** every room except Radiant Spire lends Level 10 troops, so your own troops do not matter there; Radiant Spire uses your
  own army (guide). The guide's Coliseum march is 100,000: 50,000 / 10,000 / 40,000.
- **After a loss:** the alliance says 45 / 20 / 35 for the Coliseum; the guides try 55 / 15 / 30 or 55 / 10 / 35 first.
- **Attempts:** five a day in each open room, renewed at 00:00 UTC; only a loss uses one (guide).

## 3. Playing on the phone

Taps are in the 1000-px-high preview frame used by `scripts/phone.sh` (multiply by 3.12 for the 1440 × 3120 screen).
Take one tap at a time and look at the screen before the next one.

### Taps that work

| Action | Taps |
| :--- | :--- |
| Join a rally (task 12) | Skull (≈ 421, 372) → War → Rally tab → green **+** on the rally card (≈ 410, 281) → the march screen opens with the first squad (`Te1`) loaded → **Deploy** (≈ 351, 957) |
| Alliance help (task 2) | The hand (≈ 340, 899), straight after the screenshot that shows it |
| Mail (task 11) | Envelope (≈ 421, 848; at y 890 the tap hits the chat bar). The X at the top right (≈ 434, 57) closes Mail and the chat |
| Heal (task 4) | The green **+** above the infirmary → **Heal**. Never **Finish** |
| Arena attack squad | Arena → History → a replay (when the daily challenges are 0) |

### The 30-second watcher

- **Running it:** `python3 scripts/phone_watch.py watch` runs in the background. It taps the help hand itself, then stops
  with an event:
  - `rally`, `mail`, `periodic` (after 10 minutes), `gone`, `dark` or `check`;
  - Claude handles the event and starts the watcher again.
  - `--quiet-rally N` ignores a rally already found full for N seconds.
  - Help taps are logged in `phone_shots/watch.log`.
- **Thresholds**, measured on real screens on 20 Nov (`stats` prints the current values):

  | Icon | Shown | Not shown |
  | :--- | :--- | :--- |
  | Rally skull | 0.149 red, 0.108 white | 0, 0 |
  | Help hand | 0.111 green, 0.187 white, 0.130 peach | 0, 0.029, 0 |
  | Mail count | 0.04 red | 0 |
  | World button (city screen) | over 0.07 green | |

- **Stopping it:** stopping it with `pkill` reports exit code 144. This is expected.
- **Reading the screen:** `adb exec-out screencap` without `-p` gives a 16-byte header and then raw RGBA. No image library is needed.

### Phone problems and their fixes

- **Samsung Auto Blocker:** it switches USB debugging off. The owner turns it off while Claude plays, and back on afterwards.
- **Game Booster's Touch Protection:** it darkens the game and blocks touches. Only the owner can clear it. The watcher
  reports it as `dark`.
- **Lost connection:** the phone can drop off `adb`. The owner reconnects it.

### Mistakes not to repeat

- **18 Nov, chained taps:** a chained batch of taps in Mail pressed **Share** in a battle report.
- **20 Nov, late taps:**
  - A late tap on the help hand opened the alliance chat. It was closed with the X and nothing was typed.
  - A Mail tap at y 890 opened the alliance chat.
- **Wrong buildings:**
  - The Hero Recruitment building was taken for the Arena. Back was pressed and nothing was recruited.
  - The gate by the cliff was taken for a Barricade.
- **23 Dec, tapping while the owner played:** the owner was on the phone while Claude tapped a building. A screen that changes without a tap means
  the owner is playing: take two screenshots a few seconds apart before the first tap, and stop if they differ in more than timers.
- **Wrong icon:** the key bubble was taken for a hammer (an upgrade). The owner pointed it out (20 Nov).

## 4. How the owner wants Claude to work

- **What to play:** only the tasks in `play_tasks.md`, added from the owner's own words.
  - Help and join rallies first, at once (20 Nov).
  - Join with the first squad, `Te1` (the owner said `Ter`, its old name); if its heroes are busy, join with what is free.
- **When to play:** check every 30 seconds with the watcher (20 Nov). When the owner says "when done, stop playing"
  (20 Nov), finish the current task and stop the watcher.
- **Merging:** split data updates into small chunks and merge each one (20 Nov).
- **Gift codes:** try every new code without asking ("dont need to ask me for each code", 30 Nov; task 15).
- **Pushing:** when the repo token fails, push with the computer's `gh` sign-in; never ask for a new token (30 Nov).
- **Server age and events:** use the server timeline link above.
- **Standing plans:**
  - Keep everything on the alliance's KvK save list (see `play_tasks.md`) until the alliance says to use it; the next
    KvK prepares from 28 Dec, battle 2 Jan (Unverified). Exception: the owner uses the construction and general speedups of 17 Dec on
    18 Dec (owner, 17 Dec).
  - The plans of no speedups and no upgrades other than research ended on 1 Dec (removed on 2 Dec). Town Center 24
    was done by 30 Nov.
