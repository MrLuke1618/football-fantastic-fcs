# Football: Fantastic FCs — Master Game Design, Feature Matrix & Engineering Reference (`README_ANTIGRAVITY.md`)

> **Project Title:** `Football: Fantastic FCs` (`Global Football Edition`)
> **Developer Attribution:** `@2026. Developed by MrLuke1618.`
> **Genre Identity:** `Sports • RPG • Arcade • Single Player • Simulation`
> **Living Architecture Ledger:** **ACTIVE** — *Maintained and appended on every update starting `2026-11-24`.*

---

## Section 1 — Project Identity, Vision & Multi-Genre Design Philosophy

### 1.1 Vision & Genre Pillars
**Football: Fantastic FCs** unifies deep tactical club & international squad building, real-time 2D stickman pitch simulation, character RPG progression, and broadcast-grade presentation into a single cohesive widescreen console experience:

| Pillar | Core Role in the Experience |
| :--- | :--- |
| **Sports** | Authentic rules across **24 Global, Continental & Domestic Competitions**, **398 Playable Teams** (`184` Domestic & Continental Clubs + `214` Calibrated World Nations), regulation pitch markings, offside/pressing geometry, and penalty shootouts. |
| **RPG** | **Become a Legend** (`65 → 99 OVR` custom superstar career), **50 Evolvable Non-Humanoid Mascots** (`Lv.1–10` across 3 visual evolution stages), **75 Wearable Armory Gear Items**, **50 Head Coach Couture Styles**, **50 Positional PlayStyle Badges**, and **8 Stadium Tiers**. |
| **Arcade** | Instant **60 FPS** 22-stickman top-down action, **3.5s Freeze-Frame Hero Moments** on 1v1 breakaways, `Q / W / E` Touchline Shouts, `C / Space` **Call for Pass** override, and **5-second Slow-Motion Goal Replays**. |
| **Single Player** | **50 Isolated Career Passport Save Slots** (defaulting Slot `#01` to `Playground`), **100 Claimable Career Milestones**, **12 Immortal Dynasty Legacy Quests**, **50 Viral Drama Scenarios**, and **24 Boardroom & Press Dilemmas**. |
| **Simulation** | **20 Formations**, **32 Tactical Philosophies**, **5-Family Rock-Paper-Scissors Counter Matrix** (`POS`, `PRS`, `DIR`, `LOW`, `INV`), **AI Anti-Meta Scout Counter-Lock**, squad stamina/injury rehab loops, and **12-Metric Full-Time Broadcast Telemetry**. |

### 1.2 Dual Progression Philosophy
Players can toggle freely at any time between two complementary play modes without losing career progress:
1. **Stress-Free Casual Mode (`CASUAL`):**
   - Relaxed trophy hunting, storytelling, custom celebrations, and squad collection.
   - Grants forgiving stamina conservation, reduced knock/injury incidence, a gentle `+1.8 OVR` match simulation cushion, and zero relegation game-over pressure.
2. **High-Score Competitive Dynasty Mode (`COMPETITIVE`):**
   - Designed for tactical purists climbing the **15-Tier Hall-of-Fame Benchmark Ladder** up to `50,000+ PTS` (*Grandmaster Vittorio Valenti*).
   - Computes a dynamic **`1.00x – 3.50x` Competitive Tactical Multiplier** rewarding live `1x/2x` play over instant simulation, manual tactical counter-picking (`+18%` Hard-Counter Edge), Giant-Killer upsets (`>= 8 Base OVR` underdog gap), Touchline Shouts, mid-match adaptations, and Hero Moment conversions.

### 1.3 Core UI/UX Golden Rules
- **Zero-Scroll Edge-to-Edge Widescreen Viewport:** Framed at `97vw × 95dvh` (`max-w-[1840px] max-h-[1040px]`) on desktop and `100vw × 100dvh` with `>= 48px × 48px` touch targets and `px-8` safe-zone margins on mobile (`useIsMobile()`).
- **100% Solid Opaque Surfaces:** Every backdrop, modal, card, and HUD bar uses solid `#020617` (`slate-950`) and `#0f172a` (`slate-900`) surfaces—eliminating translucent glass blur muddiness for razor-sharp contrast over pitch canvases.
- **Unified 3-Tier Console Color Hierarchy:**
  - **Tier 1 (Primary Action CTAs):** Solid Emerald (`#10b981` fill, `#020617` bold text, crisp highlight border) reserved strictly for primary forward actions (*Kick Off Match*, *Continue*, *Sign Star*).
  - **Tier 2 (Championship, Economy & Mode Indicators):** Amber-Gold (`#f59e0b` / `#fbbf24`) highlighting Dynasty Points, Club Credits (`CR`), Trophy emblems, and the Casual/Competitive mode toggle.
  - **Tier 3 (Utility & Secondary Controls):** Dark-Slate (`#0f172a`) with Emerald-trim borders (`border-emerald-500/35`) for navigation steppers, filters, language switcher, Advisor, Settings, and Help.
- **Universal Fixed Widescreen Live Preview Stage (`<ModeLivePreviewFrame>` — `46dvh`):** Shared across all **16 Modes** and the **16-Slide `? Help` Guide**, pairing a live animated 60 FPS canvas stage on top with **1-chunk-at-a-time `◀ PREV` / `NEXT ▶` steppers** + direct-jump `<select>` menus below, and enforcing a strict **`>= 12px` mobile-readable typography floor**.

---

## Section 2 — Complete Codebase & Module Architecture

Every module in the workspace has a clean, strictly typed responsibility boundary:

| Module File | Exact Architectural Role |
| :--- | :--- |
| `App.tsx` | Master session & career state machine; symmetrical **`4×4` 16-Mode Main Menu Hub**; 60 FPS ref-cached `update(dt)` / `draw(ctx)` simulation orchestrator; Pre-Match Readiness workflow; Live Match HUD & Match Options popover; Penalty Shootout loop; 3-slide Post-Match Broadcast Report; and **50-Slot Career Passport** serializer. |
| `PitchCanvas.tsx` | Live 22-stickman + referee 2D tactical pitch renderer; ball flight, spin, vertical bounce (`z`/`vz`) & turf friction physics; pass/shot trajectory arcs; stamina & boost rings; national flag kit pattern mapping; touchline wave effects; **Become a Legend** `4x` pass-priority weighting & attacking run boost; and **12-Metric Broadcast Telemetry** aggregator. |
| `UIWidgets.tsx` | Bespoke live stage canvases (`TransferScoutStageCanvas`, `TrophyVaultModePanel`, `AuthenticTournamentHubPanel`, `PassportModePanel`, `ClubAdvisorChatbotModal`), **24 Luxury Sculptural Tournament Cups** with exterior orbiting starlight (`<TournamentCupEmblem />`), multi-line collision-free `drawWrappedOutlinedLabel` typography engine, and interactive tournament bracket/table viewers. |
| `uiComponents.tsx` | Universal `<ModeLivePreviewFrame>` (`46dvh` live canvas wrapper), **17 Bespoke Animated Mode & Help Preview Canvases** (`BentoModePreviewCanvas`), **13 Non-Humanoid Mascot Anatomy Rigs**, **75 Armory Gear Visualizers**, **50 Head Coach Couture Renderers**, **Pre-Match Tactical Readiness Modal** (9 live-animated pillar cards + H2H Tunnel Clash), **Halftime Dressing Room Modal**, **Hero Moment Freeze Overlay**, **5s Goal Replay Modal**, **Console Settings Modal**, and **16-Slide Animated `? Help` Carousel**. |
| `constants.ts` | Global theme tokens, `CANVAS_UNICODE_FONT_FAMILY`, match physics constants, **24 Asset Bindings** (`ASSETS` & `JUKEBOX_TRACKS` `#1–#20`), **50 Head Coach Couture Specs** (`COACH_FASHION_STYLES`), **75 Locker Room Armory Specs** (`OUTFIT_CATALOG`: `25` Shirts, `25` Boots, `25` Accessories), **50 Non-Humanoid Mascot Specs** (`CLUB_MASCOTS`), **24 Tournament Definitions** (`TOURNAMENTS` & `TOURNAMENT_TROPHY_VISUALS`), **60 Global Transfer Stars** (`TRANSFER_MARKET`), and **184 Named Club Seeds** (`DOMESTIC_CLUB_SEEDS`). |
| `clubsData.ts` | Unified **398-Team Registry** (`184` Domestic & Continental Clubs + `214` World Nations), **20 Formations** (`FORMATIONS`), **32 Tactical Philosophies** (`TACTICAL_PHILOSOPHIES`), **5-Family Tactical Counter Matrix**, **50 Positional PlayStyles** (`PLAYSTYLE_TRAITS_CATALOG`), **32 Training Drills**, **8 Buyable Stadiums**, **4 Incremental Club Facilities** (`Lv.1–5`), **24 Multi-Region Youth Wonderkid Generator**, **100 Milestones**, and **5-Pillar Team Synergy Calculator**. |
| `worldNationsData.ts` | Complete **214 World Nations** cultural database (confederations, cities, stadiums, national colors, landmarks, ultras, derby rivals, 4-line cultural battle poems) and the **100 Stickman Goal Celebrations** choreography catalog (`STICKMAN_100_CELEBRATIONS` + 50v50 Jukebox Dance-Battle partitioner). |
| `worldRankings.ts` | Authentic **214-Nation Men's World Ranking** baseline table, tier calibration (`S+` through `Emerging`), deterministic calendar-seeded daily ranking drift (`syncDailyWorldRankings`), and dynamic post-match ranking point exchange (`recordCareerWorldRankingMatchResult`). |
| `countryFlags.tsx` | Crisp procedural SVG `<CountryFlag />`, `<ClubLogo />`, `<KitJersey />`, and HTML5 Canvas `drawCountryFlagOnCanvas` renderer covering all **214+ World Nations & Territories** with authentic heraldic stripes, crosses, stars, crescents, and emblems. |
| `tournamentEngine.ts` | Authentic multi-stage **24-Tournament Simulation Engine** supporting 4 competition structures: `GROUP_AND_KNOCKOUT` (`48`-Nation 12-Group A–L + 8 Best 3rd-Place → R32 → Final; `32`/`24`/`16`/`10`-Team cups), `SWISS_LEAGUE_AND_KNOCKOUT` (`36`-Club 6/8-MD Swiss League Phase + Ranks 9–24 Play-Offs → R16 → Final), `PURE_LEAGUE` (`20`-Club 19-MD & `18`-Club 17-MD tables), and `PURE_KNOCKOUT` (`32`-Club & `4`-Nation single-elimination brackets with penalty tiebreakers). |
| `scenariosBank.ts` *(Social & Sponsor Data)* | **55+ Live `FootyFeed` Social Threads**, **50 Interactive Viral Drama Scenarios**, **32 Pre-Match Heat Talk Face-Offs**, **24 Boardroom & Press Dilemmas**, **10 Tiered Commercial Sponsors** with LED perimeter banners & performance clauses, and **12 Immortal Dynasty Legacy Quests**. |
| `utils/helper.tsx` *(Audio, Input & Canvas Core)* | `GameAudio` singleton: hybrid instant-start HTML5 `<audio>` + sample-accurate **Web Audio Dual-Source Full-Duration Loop Scheduler** (`measureFullTrackBounds` + 512-sample smoothstep equal-power S-curve tail-to-intro bridge), 3-band BiquadFilter mastering EQ + DynamicsCompressor limiter (`STADIUM_PUNCH`, `FESTIVAL_HYPE`, `BROADCAST_CLEAN`), procedural match/crowd/whistle SFX, `0–100%` BGM/SFX/Voice mixer, `prepareCanvas` DPR scaler, `createFixedStepper`, `useInput`, `useIsMobile`, `<Overlay>`, and `<MenuOverlay>`. |
| `commentaryBank.ts` & `commentaryTTS.ts` | **1,140+ Dynamic Dual-Commentator Exchanges** for play-by-play host **Leo** and tactical analyst **Max** across **22 Languages**, paired with Web Speech API voice synthesis, per-commentator pitch/rate/voice cycling, and proportional BGM ducking (`0.16x` while speaking). |
| `i18nData.ts` & `i18nUiStrings.tsx` | Instant **`< 16ms` 22-Language Reactive Localization** (`en`, `vi`, `es`, `fr`, `de`, `it`, `pt`, `nl`, `tr`, `pl`, `id`, `ms`, `th`, `ja`, `ko`, `zh`, `ar`, `hi`, `ru`, `sv`, `el`, `tl`), `LanguageProvider`, RTL layout awareness (`ar`), and a self-mutation-safe synchronous `useLayoutEffect` + `MutationObserver` DOM/Attribute/Canvas `fillText`/`strokeText` translation bridge. |
| `multilingualInput.tsx` | OS IME composition-safe `<MultilingualNameInput />` (`isComposing` / `keyCode 229` guards), grapheme-cluster-safe `sliceGraphemes` (`Intl.Segmenter` / `Array.from`), toggleable **Virtual Native Script Pad** with live **Japanese Romaji-to-Hiragana/Katakana** & **Vietnamese Telex** automata, native character rows for all 22 languages, and international Unicode canvas font stacks. |
| `advisorChatbot.ts` | Real-time telemetry & credit-aware **Club Tactical & Financial Advisor (`💬 Advisor`)** inspecting exact `CR`, squad knocks/stamina, opponent counter-family, sponsor eligibility, and unclaimed milestone rewards to output ranked ROI action cards and 1-click mode deep-links. |
| `tv.tsx`, `types.ts`, `utils/usePlayground.ts` | Spatial D-pad / TV remote focus rover (`useTvFocusRover`), shared TypeScript domain models (`SaveProfilesRegistry`, `TournamentRunState`), and host platform lifecycle/resume integration (`usePlayground`, `usePlaygroundGameLifecycle`, `usePlaygroundResume`). |

---

## Section 3 — Complete Breakdown of All 16 Game Modes (`4×4` Grid) + Live Match & Modals

### 3.1 Symmetrical `4×4` Main Menu Hub (`01` – `16`)
Every mode opens inside the unified zero-scroll stage (`Top Bar` + `Fixed 46dvh Live Animated Canvas` + `Bottom 1-Item-at-a-Time Action Deck`):

1. **`01. Squad & XI`** — Manage up to a **26-man club roster** (`11` Starters + `5` Bench + `10` Reserves). Swap lineups, inspect positional familiarity (`100%` natural role vs. `-8%` out-of-position), equip up to **3 PlayStyle Badges** per player from the **50-Badge Catalog**, run Whole-Squad (`250 CR`) or Unit-Line (`120 CR`) training camps, trigger Sports Science Recovery (`100 CR`), or heal injured players in the Medical Clinic (`80 CR/MD`).
2. **`02. Tactics & Systems`** — Configure **20 Formations** (`4-3-3`, `3-2-4-1`, `4-2-3-1`, `3-4-2-1`, `4-4-2-DIA`, etc.), **32 Tactical Philosophies**, **10 Custom Match Balls** with distinct flight/seam geometry, **50 Head Coach Couture Styles**, and **4 Hardcore Tactical Sliders** (*Defensive Line Height*, *Pressing Trigger*, *Pass Directness*, *Match Tempo*), plus 1-click **Assistant Auto-Counter**.
3. **`03. Training Center`** — Activate **1 of 32 Specialized Stickman Training Drills** before kickoff. Each drill renders bespoke animated pitch cones/hurdles/rondos, boosts specific next-match multipliers & permanent player stats, can unlock positional PlayStyles, and carries authentic stamina/injury trade-offs.
4. **`04. Transfers & Youth`** — Dual-deck scouting hub featuring **60 Global Transfer Stars** across 4 market tiers (`400 CR` Matchday-1 Bargain Gems up to `12,000 CR` `94 OVR` World Superstars) and **24 Youth Academy Wonderkids** (`Ages 16–19`, up to `97 POT`) across **6 Global Scouting Camps** (*Domestic Hometown*, *South American Flair*, *European Tactical Lab*, *African Athletic*, *Asian Technical*, *North America & Oceania*) with 1 free scout dispatch per matchday.
5. **`05. Stadium & Club`** — Tour and unlock **8 Architectural Stadium Tiers** (*Hometown Heritage Ground* up to *Cyber Superdome* & *World Cathedral*) and upgrade **4 Incremental Club Facilities** (`Levels 1–5`: *Stadium Expansion*, *Youth Academy Lab*, *Sports Science Clinic*, *Tactical Analytics Suite*).
6. **`06. Locker Room & Armory`** — Customize Home/Away national & club kits, equip **75 Wearable Pro Gear Items** (`25` Kit Cuts & Sleeve Tech with short/long toggles, `25` Pro Football Boots including 24K sparkle cleats, and `25` On-Pitch Accessories including protective masks, goggles, GPS pods, and captain halos) individually or across the entire Starting XI, choose **50 Head Coach Couture Styles** (`Lv.1–5` Mastery), set Stadium Ambience instruments, and recite cultural battle poetry for `5/5` morale.
7. **`07. Celebrations (100)`** — Interactive choreography theater showcasing **100 Multi-Stickman Goal Celebrations** across signature slides, acrobatics, cultural dances, props, and team formations, with category filtering, randomizer, and instant assignment.
8. **`08. Stadium Music (20)`** — Full **20-Track Studio Soundtrack Jukebox** (`#1 United Under The Lights` official theme + `#2–#10` Global Stadium Anthems + `#11–#20` Festival EDM & Rave Tracks) featuring live beat-synced **50 vs. 50 Stickman Dance-Battle Stage**, scrubbable full-duration progress bar, *Loop Current Song* vs. *20-Song Radio Mix*, 3 Mastering EQ Presets, and `0–100%` BGM mixer.
9. **`09. Tournaments (24)`** — Full multi-stage tournament hub across **24 Authentic Competitions**:
   - *Global & Intercontinental (4):* `Global World Nations Cup` (48 Nations), `World Club Intercontinental Cup` (32 Clubs), `Olympic Summer U-23 Gold Medal` (16 Nations), `Continental Champions Super Trophy` (4 Champions).
   - *Continental National Cups (7):* `European Nations Championship` (24), `South American Continental Crown` (16), `African Continental Nations Cup` (24), `Asian Nations Shield` (24), `North & Central American Summit Cup` (16), `Southeast Asian Unity Cup` (10), `Arab & Gulf Nations Cup` (16).
   - *Continental Club Cups (6):* `European Elite Club Cup` (36-Club Swiss), `European Continental Trophy` (36-Club Swiss), `European Conference Shield` (36-Club Swiss), `South American Frontier Club Cup` (32), `Asian Elite Club Cup` (24), `African Club Super Cup` (16).
   - *Domestic Top-Flight Leagues & Knockout Cups (7):* `English Top-Flight First Division` (20), `Iberian Top-Flight League` (20), `Italian Peninsula First Division` (20), `German First Division` (18), `French National First Division` (18), `Brazilian National First Division` (20), `Historic English Knockout Cup` (32).
10. **`10. Social & Viral (`FootyFeed`)`** — Build club following (`125K → Multi-Million Fans`) across **55+ Live `FootyFeed` Threads** (*Spicy Clap Back*, *Classy PR Salute*, or *Creator Highlight Monetization*), resolve **50 Interactive Viral Drama Scenarios**, and lock in **32 Pre-Match Heat Talk Face-Offs** with live match buffs and high-stakes credit wagers.
11. **`11. Mascot Sanctuary`** — Adopt, feed, train, and evolve **50 Non-Humanoid Cultural & Mythic Mascots** (`Lv.1–10` across *Cub/Hatchling*, *Prime Guardian*, and *Mythic Sovereign* stages), unlocking passive team sprint/shot/tackle/stamina buffs, injury protection, and live touchline animations.
12. **`12. Become a Legend`** — Create a custom superstar (`First/Last Name` in any script, `214` Nationalities, `FWD / MID / DEF / GK`, Shirt `#1–99`, Skin Tone, Hair Style & Color, 3 PlayStyles, and Armory Gear). Starts as a fair **`65 OVR` Rookie** (resettable anytime) and grows to **`99 OVR`** via match XP, Skill Points (`SP`), and `100 CR` attribute sessions, backed by `4x` CPU teammate pass priority on the pitch.
13. **`13. Sponsors & Board`** — Manage 3 live Stakeholder Approval meters (*Press & Media*, *Investors Syndicate*, *Nation/Club Holders*), execute Matchday PR/ROI/Open-Training actions (`+600–800 CR`), resolve **24 Boardroom Dilemmas**, and sign **10 Tiered Commercial Sponsors** with signing advances, per-match payouts, performance clauses, and live stadium perimeter LED banners.
14. **`14. World Atlas (214)`** — Explore all **214 Calibrated World Nations** by confederation, inspect live daily-synced **Men's World Ranking** points & movement badges, preview national Home/Away kits & cultural poet verses, and command any nation in 1 click.
15. **`15. Trophy Vault`** — 3D-styled sculptural museum displaying all **24 Bespoke Luxury Tournament Cups** (earning `+150 CR/match` passive Museum Tour Revenue per distinct cup won), **100 Claimable Career Milestones**, **12 Immortal Dynasty Legacy Quests**, and the **15-Tier Hall-of-Fame Leaderboard**.
16. **`16. Career Passport (50 Slots)`** — Device-local multi-user profile manager supporting **50 Isolated Career Slots (`#01` – `#50`, defaulting `#01` to `Playground`)** with instant switching, copying to empty slots, inline multilingual renaming via the Virtual Native Script Pad, per-slot reset, and instant switching across all **398 Clubs & Nations**.

### 3.2 Pre-Match Readiness, Live Match Engine, Post-Match Telemetry & Global Modals
- **Pre-Match Tactical Readiness Modal:** Displays **9 Live-Animated Readiness Pillar Cards** (*Squad XI*, *Tactical Counter*, *Training Drill*, *Stadium Fortress*, *Armory & Coach*, *Mascot Aura*, *Legend Focus*, *Sponsors & Clauses*, *Heat Talk Buff*) plus a full-stage **Head-to-Head Tunnel & Tactical Clash** preview and 1-click deep-links to customize any pillar before kickoff.
- **Live 2D Match Engine & Controls:**
  - **22 Autonomous Stickmen + Match Referee + 2 Pacing Touchline Coaches + Active Touchline Mascot** inside a cheering stadium bowl with scarves, flashbulbs, tifo smoke, and localized chants.
  - **Speed & Tactical Dock:** `1x / 2x / 4x` simulation speed, live Formation & Mentality cycling, **`🙋 Call for Pass [C / Space]`** for your Created Legend, **`Q` Encourage / `W` Demand More / `E` Tighten Up** Touchline Shouts, 1-click Quick Substitution (`3` max), **`⏪ 5s Slow-Mo Goal Replay`**, **`🔥 2D Positional Heatmap & Passing Web`**, and **`⚙️ Match Options`** (live BGM/SFX sliders + `15%` External Music preset, Auto-Sub, AI Assistant Coach, Hero Moments toggle).
  - **45' Halftime Dressing Room Modal:** Choose from 4 animated stickman locker-room team talks (*Passion & Pride*, *Hairdryer Treatment*, *Tactical Chalkboard*, *Calm Composure*) granting second-half tactical multipliers.
  - **3.5s Freeze-Frame Hero Moments:** Slow-motion 1v1 breakaway spotlight offering *Finesse Top-Bins*, *Sweat Square Pass*, or *Chip/Dribble Keeper* (`+50 CR` style bonus).
  - **Interactive Penalty Shootout:** Two-phase corner reticle aiming + oscillating power bar for both player kicks and goalkeeper dives, including *Penalty Psychic* AI-lean hints.
- **12-Metric Post-Match Broadcast Report (3 Zero-Scroll Slides):**
  - *Slide 1 (Broadcast Stats):* Dual comparison bars for Possession %, Expected Goals (`xG`), Total Shots, Shots on Target, Big Chances, Passes & Accuracy %, Tackles & Interceptions, GK Saves, Corners & Set Pieces, Fouls & Offsides, Team Distance (`km`), and Avg Stamina %, plus minute-by-minute goal & assist timelines.
  - *Slide 2 (Itemized Treasury & Stakeholders):* Exact breakdown of Match Result CR, Stadium/Mascot Gate CR, Sponsors & Armory Gear CR, Triggered Performance Clauses, Museum Tour Revenue, Giant-Killer Bonus, and Stakeholder Meter deltas.
  - *Slide 3 (Man of the Match & Fitness):* Animated Post-Match Stickman Celebration scene, MOTM spotlight card, squad knocks summary, Legend XP/SP gains, and 1-click Sports Science Recovery.
- **Global Assistant & Reference Modals:**
  - **`💬 Advisor` Chatbot:** State-aware tactical & budget assistant with 6 quick-topic chips and natural-language Q&A.
  - **`⚙️ Settings` Console Modal:** 50-Slot Save Profile manager, `0–100%` BGM/SFX/Voice sliders, `15%` External Music preset, Match Duration (`90s / 180s / 300s`), Leo/Max voice cycling, and 22-language selector.
  - **`? Help` Master Guide:** 16-slide stickman-animated visual tutorial covering every mechanic and mode.

---

## Section 4 — Comprehensive Catalogue of Engineering & Game-Dev Techniques Used

1. **Responsive DPR-Scaled HTML5 `<canvas>` Architecture (`ResizeObserver` + `devicePixelRatio` Crisp Rendering):**
   - `prepareCanvas` and per-widget `ResizeObserver` hooks dynamically multiply logical canvas dimensions (`1600×900` pitch and responsive `46dvh` preview stages) by `window.devicePixelRatio` and apply `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)` so stickman linework, vector crests, and small badges render razor-sharp on Retina, 4K, and mobile OLED displays.
   - High-frequency simulation entities (`pitchPlayersRef`, `ballRef`, `particlesRef`, `coachesRef`, `replayRingBufferRef`) live strictly inside `useRef` containers stepped via `createFixedStepper(1000 / 60, 5)` so the 60 FPS loop never triggers React virtual-DOM re-render bottlenecks.

2. **Procedural Stickman Kinematics, National Flag Kit Mapping & 75-Item Wearable Layer Compositing:**
   - Every stickman footballer, referee, and head coach is procedurally rigged with sinusoidal stride cycles, velocity-lean vectors, kicking/diving poses, and cel-shaded ink outlines (`drawMatchStickmanPlayer`, `drawStickmanCoachCanvas`).
   - Jerseys dynamically map each team's `countryCode` or club palette across 7 geometric kit patterns (`SOLID`, `STRIPES`, `HOOPS`, `SASH`, `HALVED`, `CHEVRON`, `QUARTERS`) with automatic Home/Away kit-clash detection (`isKitClash`).
   - On top of the base athlete rig, `computePlayerGearBonuses` composites **25 Shirt Sleeve/Collar Cuts** (sleeveless, 3/4 raglan, lace-up, turtleneck, padded GK armor), **25 Boot Silhouettes** (laceless knit collars, fold-over tongues, 24K golden footstep sparkles), and **25 Accessories** (carbon striker masks, aero visors, kinesio tape, GPS vests, captain armbands).

3. **13 Non-Humanoid Mascot Procedural Skeleton & Particle Rigs (`Lv.1–10` 3-Stage RPG Evolution):**
   - Strictly zero humanoid costumes: all **50 Mascots** map onto **13 bespoke non-humanoid procedural anatomy rigs** (`EASTERN_DRAGON`, `WINGED_WYVERN`, `MANED_LION`, `STEALTH_FELINE`, `HOWLING_CANINE`, `NINE_TAILED_KITSUNE`, `SOARING_RAPTOR`, `TROPICAL_AVIAN`, `ARMORED_ELEPHANT`, `HORNED_UNGULATE`, `CHARGING_BULL_BEAR`, `BOUNDING_MARSUPIAL_LEMUR`, `PEGASUS_MARINE_CHIMERA`) with coat patterns (`SCALES`, `ROSETTES`, `STRIPES`, `KORU_BIOLUM`) and ambient aura particles scaling across 3 RPG evolution tiers (`Lv.1–3`, `Lv.4–7`, `Lv.8–10`).

4. **24 Bespoke Multi-Stop Metallic Gradient Silverware Silhouettes with Exterior Orbiting Starlight:**
   - Each of the **24 Tournaments** has a unique sculptural silhouette (`SPIRAL_WORLD_GLOBE`, `BIG_EARS_AMPHORA`, `LOTUS_PETAL_CHALICE`, `HEX_STAR_SHIELD_PLATE`, `SAMBA_CROWN_CHALICE`, etc.) rendered via multi-stop linear/radial gold, sterling-silver, and gemstone gradients, tiered mahogany/marble pedestals, and animated exterior orbiting starlight sparkles.

5. **Collision-Free Multi-Line Outlined Canvas Typography (`drawWrappedOutlinedLabel` + `20px–30px` Foot-to-Label Air Gap):**
   - Canvas labels use `drawWrappedOutlinedLabel` with heavy dark-slate `strokeText` halos (`lineJoin = 'round'`) behind crisp high-contrast `fillText`, automatic pixel-width word/grapheme wrapping, a strict **`20px–30px` vertical air gap** below stickman feet/shadows so labels never collide with boots, and `CANVAS_UNICODE_FONT_FAMILY` covering Latin, Vietnamese, CJK, Arabic, Devanagari, Cyrillic, Thai, and Greek scripts.

6. **5-Family Tactical Rock-Paper-Scissors Counter Matrix & Positional Familiarity Math:**
   - All **32 Tactical Philosophies** and **20 Formations** resolve into 5 tactical families: **Positional (`POS`)**, **High-Press (`PRS`)**, **Direct Transition (`DIR`)**, **Low-Block Fortress (`LOW`)**, and **Inverted Box Overload (`INV`)**.
   - Winning the pre-match or mid-match tactical matchup grants a **`+18%` Hard-Counter Edge** to pass completion, interception radius, and shot creation. Conversely, spamming the exact same formation + philosophy for `3+` consecutive matches or holding `> 62%` possession for `25+` minutes triggers an **AI Scout Counter-Lock** until the player adapts on the touchline.
   - Out-of-position starters receive a clean `-8%` familiarity multiplier (`0.92x`) while natural-role starters operate at `100%` (`1.00x`).

7. **Become a Legend `4x` CPU Teammate Pass-Priority Utility Weighting & Manual `Call for Pass` Override:**
   - `evaluateLegendPassPriorityWeight` multiplies AI teammate pass-selection utility by **`3.5x – 4.5x`** when scanning for the player's Created Legend (`isLegendSquadPlayer`) in open forward channels, while `computeLegendAttackingRunBoost` bends off-ball runs into prime 18-yard scoring pockets.
   - Pressing **`C`**, **`Space`**, or the **`🙋 Call Pass`** HUD button triggers an immediate `0.92` pass-probability override, raises the Legend's arm with a golden `PASS!` halo ring, and launches a leading through-ball to their feet.

8. **Hybrid Zero-Click HTML5 `<audio>` Startup + Sample-Accurate Web Audio Full-Duration S-Curve Tail-Bridge Looping & Proportional Commentary Ducking:**
   - Starts playback immediately on page load via an HTML5 `<audio>` deck at `0.00s`, while asynchronously fetching and decoding the `.mp3` into an `AudioBuffer`.
   - `measureFullTrackBounds` preserves **100% of every song's intro, body, and outro**, trimming only pure digital encoder padding (`< 0.002 RMS` in the final `<= 0.5s`).
   - Once `AudioContext` is running, playback hands over at the exact matching `currentTime` to a dual-source `AudioBufferSourceNode` scheduler that bridges the natural `~1.8s` outro tail into `0.00s` of the next pass using complementary 512-sample smoothstep equal-power sine/cosine S-curves ($\sin^2\theta + \cos^2\theta = 1$), routed through a 3-band BiquadFilter mastering EQ + DynamicsCompressor limiter and proportional TTS ducking (`0.16x` during speech, `0.42x` on live pitch).

9. **Dual-Layer 22-Language Instant Localization (`LanguageProvider` + Canonical-Preserving `WeakMap` + `MutationObserver` Synchronous DOM & Canvas Bridge):**
   - Switching languages in `<InstantLanguageSelect>` updates UI dictionary tokens in `< 16ms` via React context while a synchronous `useLayoutEffect` + `MutationObserver` bridge translates dynamic text nodes, attributes (`placeholder`, `title`, `aria-label`), and Canvas 2D `fillText`/`strokeText` calls—caching canonical source strings in a `WeakMap<Node, string>` and guarding against self-mutation loops.

10. **IME Composition-Safe Multilingual Text Input (`isComposing` / `keyCode 229` Guards, Grapheme-Safe Slicing & Live Romaji/Telex Automata):**
    - Global keyboard shortcuts (`Escape`, `Space`, `C`, `Q/W/E`, `1/2/3`, arrow rovers) inspect `event.isComposing || event.keyCode === 229` and focused `<input>/<textarea>/<select>` elements so CJK, Vietnamese, Arabic, Hindi, Korean, and Thai OS IME composition is never interrupted.
    - `sliceGraphemes` uses `Intl.Segmenter` (with `Array.from` code-point fallback) so multi-byte surrogates and combining marks never split into `U+FFFD` replacement characters, paired with built-in **Japanese Romaji-to-Kana** and **Vietnamese Telex** live converters inside `<MultilingualNameInput />`.

11. **Compact Delta-Based 50-Slot `localStorage` Career Profile Serialization with Quota-Safe Fallbacks:**
    - `PROFILES_REGISTRY_KEY` indexes lightweight `ProfileSlotSummary` metadata for all **50 Passport Slots**, while `fffc_profile_slot_{1..50}` stores full per-slot career payloads.
    - Before serialization, `squadsByClub` is pruned to retain only clubs with custom goals, assists, Wonderkids, Legends, or equipped Armory gear—preventing `localStorage` 5MB quota exhaustion even when all 50 slots are populated—and updates in-memory state first so restricted/sandboxed storage never blocks gameplay.

12. **Deterministic Daily Calendar-Seeded World Ranking Drift (`214` Nations):**
    - `syncDailyWorldRankings` hashes the current ISO calendar date (`YYYY-MM-DD`) to compute deterministic daily international fixture micro-movements across all **214 Nations**, layered with persistent user career match results (`recordCareerWorldRankingMatchResult`) so global standings feel alive every day.

13. **Heuristic State-Inspection Club Advisor Engine (`0 CR` Bootstrapper & Exact-Cost ROI Scorer):**
    - `advisorChatbot.ts` inspects live treasury `CR`, injured/fatigued starters, tactical counter verdict, unsigned eligible sponsors, free matchday youth scout availability, and unclaimed Trophy Vault milestones—providing zero-cost `0 CR` bootstrapping actions when broke (`+2,100 CR` from Matchday Stakeholder Actions + Free Wonderkid Scout + Auto-Counter) and ranked CR-per-OVR ROI upgrades when funded.

---

## Section 5 — Asset Library Inventory (`24` Registered Media Assets)

### 5.1 Visual Vector Assets (`4` Image Assets in `assets/images/`)
| # | Asset ID | File Path | Role in Game |
| :---: | :--- | :--- | :--- |
| 1 | `premier_division_shield` | `assets/images/premier_division_shield.png` | League & Club Dossier header crest emblem (`655×758` aspect ratio preserved). |
| 2 | `dynasty_cup_trophy` | `assets/images/dynasty_cup_trophy.png` | Championship silverware emblem across Cup headers and Victory ceremonies (`682×630`). |
| 3 | `match_soccer_ball` | `assets/images/match_soccer_ball.png` | Broadcast header & shootout match ball emblem (`690×691`). |
| 4 | `manager_tactical_board_icon` | `assets/images/manager_tactical_board_icon.png` | Formation & tactical clipboard badge (`813×541`). |

### 5.2 Studio Soundtrack Assets (`20` Full-Duration Tracks in `assets/audio/`)
| # | Asset ID | Title & Artist | BPM & Musical Style | File Path |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `bgm_united_under_the_lights` | **United Under The Lights** — *The Fantastic FCs Orchestra & Brass* | `128 BPM` • Official Stadium Unity Theme (`#1` Default) | `assets/audio/bgm_united_under_the_lights.mp3` |
| 2 | `bgm_one_pitch_one_world` | **Carnival Cup Brass Chant** — *Copa Brass & Surdo Collective* | `128 BPM` • Latin-Cup Brass Call-and-Response Anthem | `assets/audio/bgm_one_pitch_one_world.mp3` |
| 3 | `bgm_hearts_of_the_stadium` | **Terrace Seven-Stomp Anthem** — *Terrace Floodlight Riff Kings* | `124 BPM` • E-Minor Octave Bass-Riff & Stadium Stomp | `assets/audio/bgm_hearts_of_the_stadium.mp3` |
| 4 | `bgm_rhythm_of_the_beautiful_game` | **Savanna Golden Pitch Groove** — *Ubuntu Soukous & Brass Ensemble* | `127 BPM` • Afro-Stadium Soukous Guitar & Marimba | `assets/audio/bgm_rhythm_of_the_beautiful_game.mp3` |
| 5 | `bgm_anthem_of_sixty_four_dreams` | **Floodlight Walkout Fanfare** — *Continental Philharmonic & Beats* | `126 BPM` • Baroque String Ostinato & Royal Fanfare | `assets/audio/bgm_anthem_of_sixty_four_dreams.mp3` |
| 6 | `bgm_saturday_terrace_brotherhood` | **Matchday Indie Kickoff** — *Saturday 3PM Britpop Club* | `130 BPM` • Britpop Breakbeat & Indie Guitar Charger | `assets/audio/bgm_saturday_terrace_brotherhood.mp3` |
| 7 | `bgm_golden_goal_horizon` | **Copacabana Goalazo Drop** — *Copacabana Sound System* | `132 BPM` • Brazilian Batucada Samba-House & Horn Drop | `assets/audio/bgm_golden_goal_horizon.mp3` |
| 8 | `bgm_rising_dragons_of_the_pitch` | **Summer Euro Festival Horizon** — *Continental Riviera House* | `128 BPM` • Euphoric Summer Tournament Piano House | `assets/audio/bgm_rising_dragons_of_the_pitch.mp3` |
| 9 | `bgm_grassroots_to_glory` | **Joga Bonito Freestyle Soul** — *Carioca Pandeiro Collective* | `120 BPM` • Bossa-Funk Breakbeat, Pandeiro & Flute/Horns | `assets/audio/bgm_grassroots_to_glory.mp3` |
| 10 | `bgm_legends_of_unity_finale` | **Banners of Glory** — *Global Trophy-Lift Choir & Brass* | `124 BPM` • Upright Piano, Tom-Tom March & Trophy Brass | `assets/audio/bgm_legends_of_unity_finale.mp3` |
| 11 | `bgm_edm_festival_mainstage` | **Mainstage Horizon Rush** — *Aurora Supersaw Collective* | `128 BPM` • Mainstage Progressive House Supersaw EDM | `assets/audio/bgm_edm_festival_mainstage.mp3` |
| 12 | `bgm_edm_bigroom_pyro_drop` | **Big-Room Pyro Stadium Drop** — *Titan Bass & Pyro Crew* | `130 BPM` • Big-Room Brass-Synth Stabs & Sub-Kick Drop | `assets/audio/bgm_edm_bigroom_pyro_drop.mp3` |
| 13 | `bgm_edm_future_house_bounce` | **Future House Metallic Bounce** — *Neon Hexagon Groove* | `126 BPM` • Swung Shuffle Hi-Hats & Metallic FM Bass | `assets/audio/bgm_edm_future_house_bounce.mp3` |
| 14 | `bgm_edm_latin_carnival_house` | **Latin Carnival Tech-House** — *Sol & Trompeta Syndicate* | `128 BPM` • Tropical Conga Tech-House & Blazing Trumpets | `assets/audio/bgm_edm_latin_carnival_house.mp3` |
| 15 | `bgm_edm_disco_laser_funk` | **Nu-Disco Laser Funk** — *Riviera Mirrorball Club* | `124 BPM` • Octave Slap-Bass, Funk Guitar & Disco Strings | `assets/audio/bgm_edm_disco_laser_funk.mp3` |
| 16 | `bgm_edm_floodlight_trance_rave` | **Floodlight Trance Rave 138** — *Elysium Laser Orchestra* | `138 BPM` • Gated Synth Arpeggios & Hands-Up Trance Lead | `assets/audio/bgm_edm_floodlight_trance_rave.mp3` |
| 17 | `bgm_edm_afro_house_festival` | **Afro-House Log-Drum Festival** — *Savanna & Sunrise Sound* | `125 BPM` • Amapiano Log-Drum Sub-Bass & Marimba Plucks | `assets/audio/bgm_edm_afro_house_festival.mp3` |
| 18 | `bgm_edm_cyber_electro_arena` | **Cyber Electro Synthwave Arena** — *HyperGrid 2088* | `132 BPM` • Gritty Sawtooth Electro Bass & Neon Synth Lead | `assets/audio/bgm_edm_cyber_electro_arena.mp3` |
| 19 | `bgm_edm_skyline_dnb_rush` | **Skyline Drum & Bass Rush** — *SubZero Velocity UK* | `172 BPM` • Liquid Piano Chords, Fast Breakbeats & Reese Sub | `assets/audio/bgm_edm_skyline_dnb_rush.mp3` |
| 20 | `bgm_edm_trophy_rave_finale` | **Trophy Rave Finale** — *Grand Cathedral Festival All-Stars* | `128 BPM` • Royal Trophy Fanfare + Festival Supersaw Finale | `assets/audio/bgm_edm_trophy_rave_finale.mp3` |

---

## Section 6 — Living Update & Architecture Changelog

> ### 📌 MANDATORY MAINTENANCE PROTOCOL (EFFECTIVE `2026-11-24` ONWARD)
> **Every future code, content, UI/UX, audio, localization, balance, or asset update to `Football: Fantastic FCs` MUST append a dated, versioned entry to Section 6 of `README_ANTIGRAVITY.md` (kept synchronized across `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`, and `README_ANTIGRAVITY.md`).**
> Each entry must list: **(1) Date & Version**, **(2) Modified Files**, **(3) New/Updated Features & Balance Changes**, and **(4) Engineering Techniques Introduced or Refined**.

### `v1.0.0 — 2026-11-24` *(Baseline Master Architecture & Full 16-Mode Global Release)*
- **Deliverable Initialized:** Authored `README_ANTIGRAVITY.md` in the asset library (`assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`, and project root `README_ANTIGRAVITY.md`) as the living architectural and game-design source of truth.
- **Complete Feature State Logged:**
  - **Symmetrical `4×4` 16-Mode Console Hub:** `01. Squad & XI` through `16. Career Passport` standardized on `<ModeLivePreviewFrame>` (`46dvh` live canvas + 1-item-at-a-time steppers + `>= 12px` mobile-readable HUD typography + two-line PlayStyle sub-deck cards) with streamlined top navigation.
  - **Teams & Competitions:** **398 Playable Teams** (`184` Domestic & Continental Clubs + `214` Calibrated World Nations with daily-synced rankings) competing across **24 Multi-Stage Tournaments** (`48`-Nation 12-Group A–L, `36`-Club Swiss League Phase, `32/24/20/18/16/10/4`-Team leagues & knockouts) with **24 Bespoke Sculptural Cups** & exterior orbiting starlight.
  - **Deep RPG & Customization:** **Become a Legend** (`65 → 99 OVR` with `4x` pass priority & `Call for Pass`), **50 Non-Humanoid Mascots** (`13` procedural rigs, `Lv.1–10`), **75 Locker Room Armory Items** (`25` Shirts, `25` Boots, `25` Accessories), **50 Head Coach Couture Styles**, **50 Positional PlayStyles**, **32 Tactical Philosophies**, **20 Formations**, **32 Training Drills**, **100 Stickman Celebrations**, **100 Claimable Milestones**, and **12 Dynasty Legacies**.
  - **Social, Boardroom & AI Systems:** **`FootyFeed` Social Studio** (`55+` threads, `50` viral scenarios, `32` Heat Talk face-offs), **Sponsors & Board** (`10` sponsors + `24` dilemmas), and the credit/telemetry-aware **`💬 Advisor` Chatbot**.
  - **Audio, Localization & Persistence:** **20 Full-Duration Studio Songs** with Web Audio dual-source S-curve tail-bridge looping & `0–100%` BGM/SFX/Voice mixer (`15%` external music preset), **1,140+ Leo & Max Commentary Exchanges**, instant **22-Language Localization** + `MutationObserver` DOM/Canvas bridge, IME-safe `<MultilingualNameInput />` with Romaji/Telex pads, and **50 Isolated Career Passport Slots** (Slot `#01` defaulting to `Playground` and `20px–30px` foot-to-label canvas clearance).

### `v1.1.0 — 2026-11-24` *(Update Part 1 of 3: Main Menu Row Cleanup, Live Through Balls `[T]` & 3D-Arc Wing Crossing + Aerial Duels `[X]`)*
- **Modified Files:** `App.tsx`, `PitchCanvas.tsx`, `clubsData.ts`, `types.ts`, `uiComponents.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `commentaryBank.ts`, `commentaryTTS.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Main Menu Matchup & Command Box 2-Row Streamlining:**
     - **Single-Line Matchup Row:** Consolidated `[Scope ▼ (compact emoji label)]` `[◀]` `[Home Club Crest + Flag + Kit + Truncated Name + OVR]` **`VS`** `[Away Club Crest + Flag + Kit + Truncated Name + OVR]` `[▶]` onto a single crisp horizontal row (`flex-nowrap` with `flex-1 min-w-0` cards, `truncate` club names, and `shrink-0` emblems/OVR badges).
     - **Relocated Play-Mode Pill into Command Row:** Moved `[🏆 Competitive (1x–3.5x)]` / `[🛡️ Stress-Free Casual]` out of the Matchup Row and directly into the left group of the Command Row beside `[📊 Readiness]`, `[🌍 398 Teams & Cups]`, and `[👁️ Peek Pitch]`, opposite `[⚡ Instant Sim]` and `[▶ KICK OFF MATCH]`—freeing vertical breathing room for all **16 `4×4` mode cards** and their right-side status pills.
  2. **Live Match `Through Ball` (`[T]` Key / `⚡ Through Ball [T]` HUD Button + AI Build-Up + Hero Vision):**
     - Pressing **`T`** (IME- & input-guarded) or tapping **`⚡ Through Ball [T]`** in the Live Match Bottom Action Bar scans for the best forward/winger/attacking midfielder making a run (prioritizing `★ YOU` Created Legend & `Line Ghost` sprinters) and threads a weighted lead pass into open space ahead of their sprint vector.
     - Added **`⚡ THREAD THROUGH BALL`** (`THREAD_THROUGH_BALL`) to **Hero Vision Freeze-Frame Moments** (`HeroMomentFreezeOverlay`) when playmakers enter the attacking third outside the penalty box with a sprinting forward ahead, plus organic AI playmaker through-balls (`MID_THREAD_NEEDLE`, `TIKI_TAKA_MAESTRO`, `MID_ENGANCHE_CREATOR`, `MID_DEEP_REGISTA`, `DEF_BALL_PLAYING_QB`).
     - Weighted completion math (`evaluateThroughBallOutcome`) factors passer `Passing` + **Incisive/Pinged Pass (`+18%`)** + runner `Pace` & **Line Ghost (`+18%`)** + **`DIR` / `PRS` Tactical Family (`+12%`)** vs. nearest defender `Tackling` & **Intercept PlayStyle**.
  3. **Live Match `Wing Crossing` (`[X]` Key / `🎯 Cross Box [X]` HUD Button + True 3D-Arc `ballZ` + Aerial Jump Duels):**
     - Pressing **`X`** or tapping **`🎯 Cross Box [X]`** switches play diagonally to an open winger/overlapping fullback when in central midfield, or whips a curling 3D-arc cross toward the **Penalty Spot** or **Far Post** when on the flanks/final third (also triggered organically by wide wingers & overlapping fullbacks).
     - **3D Parabolic Flight & Aerial Duels (`evaluateAerialCrossDuel`):** Crosses follow a quadratic Bezier swerve curve with parabolic `ball.z` elevation (`76–88px` apex, soaring above ground tackles when `ball.z >= 22`) and a dark elliptical turf shadow; at the drop zone, both the target Striker and marking Center-Back/GK physically leap upward (`jumpOffsetY`), resolving into a **Bullet Header** (`🗼 HEADER!`), **Acrobatic Scissor Volley** (`💥 VOLLEY!` pose), **Towering Headed Clearance**, or **GK Cross-Claimer Punch** weighted by `Whipped Cross` (`+20%`) and `Aerial Hammer` / `Aerial Fortress` / `Acrobatic Volley` (`+22%`).
  4. **22-Language Localization & Commentary:** Added `Through Ball`, `Cross Box`, `THREAD THROUGH BALL`, `HEADER!`, `VOLLEY!`, and `AERIAL DUEL WON!` across all **22 languages** plus dedicated Leo & Max commentary calls (`speakThroughBall`, `speakWingCrossOrAerial`).
- **Engineering Techniques Introduced / Refined:**
  - Quadratic Bezier lateral swerve (`crossControlX`, `crossControlY`) coupled with sinusoidal 3D vertical lift (`ball.z`) and dynamic turf shadow scaling in both live `draw()` and `GoalReplayModal`.
  - Per-entity vertical impulse kinematics (`jumpOffsetY` / `jumpVelY`), directional cyan/emerald sprint burst lines (`sprintTrailActive`), `'VOLLEY'` scissor-kick stickman pose rotation, and turf trajectory overlays (`drawThroughBallLeadLane`, `drawWhippedCrossArcOverlay`).

### `v1.2.0 — 2026-11-24` *(Update Part 2 of 3: Real-Time Offside Engine & Behind-the-Taker Set-Piece Camera)*
- **Modified Files:** `App.tsx`, `PitchCanvas.tsx`, `types.ts`, `utils/helper.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `commentaryBank.ts`, `commentaryTTS.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Real-Time Second-Last-Defender Offside & Assistant Referee Flag Engine:**
     - Snapshots `secondLastDefenderX` (`computeSecondLastDefenderSnapshot` sorting all 11 defending players by distance to their own goal line across the standard `105m` / `1496px` regulation pitch), `ballReleaseX`, and `receiverXAtPass` at the exact moment any forward pass, Through Ball (`[T]`), Wing Cross (`[X]`), or Call-for-Pass (`[C]`) leaves the passer's boot into the opponent's half (`evaluatePassOffsideSnapshot`).
     - Factors **Line Ghost** (`FWD_GHOST_BEHIND_LINE`, `SPEED_DEMON`, `MID_HALF_SPACE_INFILTRATOR`) timing instinct pullbacks and **Offside Trap Marshal** (`DEF_OFFSIDE_MARSHAL`) defensive line synchronization.
     - **Case A — Clear Offside (`marginMeters > 1.5m`):** Sounds the procedural referee pea-whistle (`gameAudio.playWhistle('SHORT')`), raises the **Touchline Assistant Referee's** red-and-gold 2×2 checkered flag (`drawTouchlineAssistantReferees`), flashes a vertical dashed Amber/Red Offside Check Laser Line (`drawOffsideCheckLaserOverlay`) with a `🚩 OFFSIDE (+X.Xm)` callout badge, increments `homeOffsides` / `awayOffsides`, and awards an **Indirect Free Kick** back to the defending team at `(secondLastDefenderX, receiverY)`.
     - **Case B — Razor-Thin Margin (`0.05m <= marginMeters <= 1.5m` — `KEEP FLAG DOWN`):** Stores `pendingTightOffsideCheck` on the active attack sequence and lets play continue; if the attack culminates in a goal, resolves tight offsides (`> 0.35m` chalks off the goal with double whistle + `🚩 GOAL DISALLOWED — OFFSIDE (+X.XXm)!`, while `<= 0.35m` flashes `✅ ONSIDE CONFIRMED` and attaches `tightOffsideCheck` to `MatchGoalEvent` for Part 3's VAR Review integration).
  2. **Dynamic Behind-the-Taker 2.5D Perspective Set-Piece Camera (`drawSetPieceBehindCameraCanvas`):**
     - Smooth ease-out camera transition (`cameraBlend: 0 → 1` over `~330ms`) into a full **2.5D Over-the-Shoulder Stadium Perspective** featuring a 3/4 back-view Set-Piece Taker (displaying surname & jersey number on back), `3–5` stickman Defensive Wall at `9.15m` with vanishing spray foam, front-facing swaying/diving Goalkeeper inside a 3D-depth Goal Frame & animated Net Mesh, cheering multi-tier stands, and a live **Curved Magnus Spin Flight Preview Arc** + movable `🎯` reticle.
     - **Interactive Direct Free Kicks (`18m–30m`):** Aim via mouse/touch drag-or-tap on the goalmouth or Arrow Keys/WASD, select Spin (`[↺ Left Curl]`, `[⚡ Knuckleball]`, `[↻ Right Curl]`), and lock the Sweet-Spot Power Meter (`< 35%` sneaky Under-the-Jumping-Wall Grass-Cutter; `65%–88%` Top-Bin Whipped Bender with `Deadball` boost; `> 94%` overhit risk) or tap `[⚡ Quick Sim Kick]`. When defending CPU Free Kicks, command `[🧱 Jump Wall: ON / STAY]` and select from **5 GK Dive Zones** (`↖ TL`, `↙ BL`, `🧤 Stay Center`, `↗ TR`, `↘ BR`).
     - **In-Match Regulation Time Penalties (`1'–90'`) & Knockout Shootouts:** Reckless box tackles award live `11.0m` Regulation Penalties in the Behind-the-Taker 2.5D Camera (adding `[🪶 Panenka Chip]` and *Penalty Psychic* corner-lean hints); post-`90'` Knockout Shootouts now share the exact same 2.5D broadcast camera and split top/bottom non-overlapping HUD.
     - **Swinging Corner Kicks (`[1] In-Swinger`, `[2] Out-Swinger`, `[3] Short Corner`):** Deflected box blocks and wide GK parries assemble `10` attacking & defending stickmen inside the 18-yard box with a fast `4.0s` auto-delivery countdown selector resolving into inward 6-yard curls, outward penalty-spot/far-post arcs, or driven short-corner box-edge routines.
  3. **22-Language Localization, Dual Commentary & Telemetry:** Added 16 new Offside & Set-Piece UI strings across all **22 languages**, `120` new Leo & Max exchanges (`OFFSIDE_TRAP_CAUGHT`, `SET_PIECE_DANGER`, `speakOffsideCall`, `speakSetPieceEvent`), procedural two-tone referee pea-whistle synthesis (`playWhistle`), and itemized `Corners` / `Offsides` tracking in the 12-Metric Post-Match Broadcast Report.
- **Engineering Techniques Introduced / Refined:**
  - 3D-to-2.5D perspective foreshortening & Magnus lateral spin curve projection (`sampleSetPieceBallTrajectory`, `evaluateInteractiveSetPieceOutcome`) with height-gated `9.15m` jumping wall foot/head collision windows (`wallFootFloor` vs. `wallHeadTop`).
  - Dual-touchline Assistant Referee tracking (`drawTouchlineAssistantReferees`) synchronized continuously to each team's live `secondLastDefenderX` coordinate.

### `v1.3.0 — 2026-11-24` *(Update Part 3 of 3: VAR Broadcast Review Studio, Straight Red Cards & Set-Piece Specialists)*
- **Modified Files:** `App.tsx`, `PitchCanvas.tsx`, `UIWidgets.tsx`, `uiComponents.tsx`, `types.ts`, `i18nData.ts`, `commentaryBank.ts`, `commentaryTTS.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **VAR Broadcast Review Studio (`VarReviewState` — `OFFSIDE_GOAL`, `PENALTY_CONTACT`, `CARD_UPGRADE`):**
     - **Semi-Automated Offside Checks (`OFFSIDE_GOAL`):** Marginal or tight goal sequences pause live play for a `4.2s` VAR Broadcast Review, rendering vertical `#38BDF8` defender vs. `#EF4444`/`#10B981` attacker laser lines, a shaded semi-automated projection band, centimeter delta tag (`OFFSIDE BY Xcm` / `ONSIDE`), and top broadcast decision banner (`ONSIDE: GOAL STANDS!` or `OFFSIDE: NO GOAL!`) via `drawVarReviewOverlay`. Disallowed goals return possession to the defending goalkeeper at `defenderLineX` and record offside telemetry.
     - **Penalty Contact & Touchline Monitor (`PENALTY_CONTACT`):** Reckless penalty-box challenges trigger a `4.5s` VAR pitchside monitor check where the referee (`drawMatchRefereeStickman`) flashes the animated `[ VAR ]` TV gesture beside an animated scanline touchline monitor booth and pulsing box scan zone before awarding a `REGULATION_PENALTY` (`PENALTY AWARDED!`) or waving play on (`PLAY ON - CLEAN TACKLE!`).
     - **Serious Foul & Straight Red Card Upgrades (`CARD_UPGRADE`):** Dangerous open-play fouls can escalate to a `[ VAR SERIOUS FOUL CHECK ]` where the referee displays Yellow (`YELLOW CARD STANDS!`) or upgrades to a Straight Red Card (`STRAIGHT RED CARD!`). Sent-off players (`redCarded: true`) drop to `0.34` opacity with a red-card indicator badge, exit active play to the touchline, cannot be substituted, and are excluded from passing, tackling, and offside-line calculations (capped at max 2 red cards per team).
     - **Interactive Manager VAR Reactions (`Appeal to Ref` / `Calm Squad`):** During active unresolved VAR checks, managers can fire one touchline reaction (`handleVarReaction`): **`Appeal to Ref`** applies marginal pressure on razor-thin calls, while **`Calm Squad`** restores `+5%` stamina and grants a `6s` composure boost (`boostTimer`) to active Home players.
     - **VAR Frequency Setting (`varFrequency`):** Configurable in `ConsoleSettingsModal` (`GAMEPLAY` tab) across **`Realistic`** (`realistic`), **`High Drama`** (`high`), and **`OFF`** (`off`), and persisted per Career Passport slot (`SavedCareerState` & `ProfileSlotSummary`).
  2. **Set-Piece Specialists & Captain Assignment (`SetPieceSpecialists`):**
     - Added per-squad specialist designation (`freeKickTakerId`, `penaltyTakerId`, `leftCornerTakerId`, `rightCornerTakerId`, `captainId`) with automatic XI reconciliation (`reconcileSpecialistsWithSquad`) and 1-click **`Auto-Assign Best Specialists`** (`computeBestSetPieceSpecialists`) weighted by shooting, passing, rating, `Deadball` / `Whipped Cross` / `Captain Aura` PlayStyles, and Created Legend priority.
     - Exposed in both **`01. Squad & XI`** (`StartingXiPlayerSpotlightCarousel` Sub-Deck `6/6`) and **`02. Tactics`** (`SPECIALISTS` mode `5/5`), and wired directly into `startInteractiveSetPiece`, `triggerMatchCornerKick`, and `executeCornerDelivery`.
  3. **Visual Guide, 22-Language Localization & Dual Commentary Expansion:**
     - Added Help Slide `#17` (Through Balls, 3D Crosses & Offside Engine), Slide `#18` (Set-Piece Camera & Specialists), and Slide `#19` (VAR Broadcast Review Studio) with live 60 FPS canvas demonstrations in `HelpTutorialStageCanvas` (`UIWidgets.tsx`).
     - Added 13 Part 3 UI localization keys (`varReview`, `varFrequency`, `realistic`, `highDrama`, `appealToRef`, `calmSquad`, `setPieceSpecialists`, `freeKickTaker`, `penaltyTaker`, `leftCornerTaker`, `rightCornerTaker`, `autoAssignBestSpecialists`, `straightRedCard`) plus VAR overlay phrase translations across all **22 languages** in `i18nData.ts`.
     - Added `VAR_CHECK`, `VAR_ONSIDE`, `VAR_OFFSIDE`, `VAR_PENALTY`, `VAR_CLEAN`, and `VAR_RED` commentary pools plus 22-language localized VAR exchanges (`VAR_COMMENTARY_BY_LANGUAGE`, `getLocalizedVarCommentary`) and `dualCommentary.speakVarReview` in `commentaryBank.ts` and `commentaryTTS.ts`.
- **Engineering Techniques Introduced / Refined:**
  - Deterministic VAR review state machine (`varReviewRef` / `activeVarReviewUi`, `pendingVarGoalMetaRef`, `pendingVarFoulMetaRef`) pausing simulation ticks cleanly while keeping broadcast canvas animations, referee gestures, and touchline manager reaction controls responsive at 60 FPS.
  - Persistent per-slot serialization and reconciliation of `varFrequency` and `setPieceSpecialists` across all 50 Career Passport profiles without cross-slot state bleed.

### `v1.4.0 — 2026-11-25` *(Paginated `2×2` Console Main Menu Grid, Swipe/Arrow Paging & 22-Language Page Labels)*
- **Modified Files:** `App.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Paginated `2×2` Console Main Menu Grid (`menuPage: 0 | 1 | 2 | 3`):**
     - Replaced the 16-card `4×4` Main Menu grid with a spacious **Paginated `2×2` Console Grid** (`4` large mode cards per page across `4` themed pages = all `16` modes):
       - **Page 1 (`01–04` • *Squad & Tactical Core*):** `01. SQUAD & XI`, `02. TACTICS`, `03. TRAINING`, `04. TRANSFERS`.
       - **Page 2 (`05–08` • *Stadium, Gear & Stage*):** `05. STADIUM`, `06. LOCKER ROOM`, `07. CELEBRATIONS`, `08. JUKEBOX`.
       - **Page 3 (`09–12` • *Global Cups, Media & Legend*):** `09. TOURNAMENT`, `10. SOCIAL`, `11. CLUB MASCOT`, `12. LEGEND CAREER`.
       - **Page 4 (`13–16` • *Boardroom, Atlas, Vault & Profile*):** `13. SPONSORS`, `14. WORLD ATLAS`, `15. TROPHIES`, `16. PASSPORT`.
     - Enlarged preview stages (`<BentoModePreviewCanvas>`) and card titles (`text-xs sm:text-sm md:text-base`), and made every card's `metricPill` status badge visible across all mobile, tablet, and desktop screen sizes (`flex-wrap sm:flex-nowrap` card footer).
  2. **Interactive Page Controls Bar, Touch Swipe & Keyboard Arrow Navigation:**
     - Added a Tier-3 Page Controls Bar directly above the `2×2` grid featuring **`◀ PREV 4`**, 4 clickable page pills (`1 • 01–04` … `4 • 13–16`) + localized active page group badge, and **`NEXT 4 ▶`** with `>= 48×48px` mobile touch targets.
     - Added horizontal touch-swipe gesture support (`onTouchStart` / `onTouchEnd` with `>= 45px` threshold and `|dx| > |dy|` guard so vertical mobile scrolling is preserved) and context-aware `ArrowLeft` / `ArrowRight` keyboard paging on the Main Menu (preserving Club Dossier cycling when the Dossier modal is open and guarding IME/input elements).
     - Improved Row A Matchup Header wrapping on narrow mobile viewports (`flex-wrap sm:flex-nowrap`, `w-full sm:w-[192px]` Scope selector) so `VS` and the away club card never clip off-screen.
  3. **22-Language Localization Expansion:**
     - Added `prev4`, `next4`, `pageGroup1`, `pageGroup2`, `pageGroup3`, and `pageGroup4` across all **22 supported languages** in `i18nData.ts` (`LanguageSpec['ui']`, `LANGUAGES_LIST`, and `PHRASE_TABLE_21`) and `i18nUiStrings.tsx` (`UiTranslationDict`, `EN_UI`, and `UI_STRINGS_BY_LANG`).
- **Engineering Techniques Introduced / Refined:**
  - Unified `menuPages` declarative slice partitioning (`0..3`, `4..7`, `8..11`, `12..15`) paired with DPR-aware `ResizeObserver` canvas scaling inside `2×2` grid cells and directional horizontal swipe gating (`|dx| >= 45 && |dx| > |dy|`).

### `v1.5.0 — 2026-11-25` *(Zero-Void Proportional Flex Architecture & Live Mini Animated Canvases Across All 16 Modes & Modals)*
- **Modified Files:** `UIWidgets.tsx`, `uiComponents.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Zero-Void Proportional Flex Architecture Across All 16 Modes & All Modals:**
     - Upgraded `<ModeLivePreviewFrame>` (`MODE_LIVE_PREVIEW_FRAME_CLASS`) from a capped `h-[46dvh]` height to `flex-1 min-h-[210px] sm:min-h-[250px]` so live animated stages across Modes `01–16` and `? Help` expand organically to fill available widescreen viewport height.
     - Converted bottom Row 3 action/info decks and card/modal flex columns from `flex-col justify-between` / `my-auto` stretching voids into tight `shrink-0 flex flex-col justify-start gap-2` stacks across Modes `01–16`, Main Menu Hub, `Select Team & Cup`, `Pre-Match Readiness`, `Halftime Tactical Briefing`, `Full-Time Post-Match Report`, `Profiles`, `How to Play`, `Settings`, `Pause Menu`, `Club Advisor`, `Goal Replay`, and `Language Selector`.
  2. **14-Kind `<LiveMiniSceneCanvas>` Micro-Stages Inside Cards & Modals (`UIWidgets.tsx`):**
     - **Set-Piece Specialists (`01. Squad & XI` Sub-Deck `6/6` & `02. Tactics` `SPECIALISTS` `5/5`):** Added live `66–68px` Stickman `<canvas>` micro-stages inside all 5 specialist cards (`specialist_free_kick`, `specialist_penalty`, `specialist_left_corner`, `specialist_right_corner`, `specialist_captain`) rendering the selected player's club kit and jersey number in action.
     - **`05. Stadium` 4 Facility Wing Cards:** Replaced the single-wing text toggle with a Stadium Bowl strip plus 4 simultaneous Facility Wing cards (`Main Bowl`, `Youth Lab`, `Science Wing`, `Analytics Tower`), each featuring a `64px` live animated `<LiveMiniSceneCanvas>` (`stadium_main_bowl`, `stadium_youth_lab`, `stadium_science_wing`, `stadium_analytics_tower`) and 1-tap upgrade button.
     - **`16. Passport` & `Profiles` Modal:** Embedded `passport_slot` live Stickman Captain + Guardian Mascot + National Flag preview inside the slot inspector deck alongside an expanded `flex-1 min-h-[168px]` `ProfilePassportBannerCanvas`.
     - **`Select Team & Cup` Modal & Pause Menu:** Added `team_captain_flag` and `luxury_cup_stage` live canvases inside the Home Club card, Away Rival/Active Cup strip, and Pause Menu Left Hero card.
     - **Halftime Dressing Room & Full-Time Post-Match Report:** Upgraded `HalftimeDressingRoomModal` canvas to responsive DPR scaling via `useLivePreviewSize` + `prepareResponsiveStage` (horizontally centered on widescreen); added `post_match_celebration` alongside the 12-Metric Broadcast Statistics (Slide 0), `luxury_cup_stage` on the Treasury/Stakeholder slide (Slide 1), and full-height `PostMatchStickmanScene` expansion on Slide 2.
- **Engineering Techniques Introduced / Refined:**
  - Decoupled flex-grow stage (`flex-1 min-h-[210px]`) vs. `shrink-0 justify-start` control deck pattern eliminating vertical hollow gaps across arbitrary aspect ratios while preserving mobile touch targets (`>= 48×48px`) and decoupled `overflow-y-auto` scroll containers.
  - Lightweight `ResizeObserver` + DPR-scaled `<LiveMiniSceneCanvas>` renderer (`260×88` logical coordinate projection with uniform aspect containment) supporting 14 distinct animated football micro-scenes at 60 FPS.

### `v1.6.0 — 2026-11-25` *(Independent Home & Away Team Arrow Switchers + Header & Matchup Pill Fit Polish)*
- **Modified Files:** `App.tsx`, `uiComponents.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Independent `[◀] [Home Club] [▶]` & `[◀] [Away Club] [▶]` Matchup Switchers (`App.tsx`):**
     - Replaced coupled cycling with dedicated per-side arrow switchers (`handleCycleHomeClub` and `handleCycleAwayClub`) on the Main Menu Row A matchup bar so each arrow cycles **only its own team** through the active **398-team pool** (`184` Domestic & Continental Clubs + `214` World Nations via `filterSelectableTeams`), automatically skipping the opposing side's team ID to avoid mirror matchups without altering the opposing team or resetting the active tournament.
     - Added `handleSelectAwayClub` and `preserveOpponent` support in `handleSelectClub` so cycling or picking the Home club preserves the active Away opponent (`manualOpponentIdRef`) and updates the live matchup seamlessly.
  2. **Manual Away Opponent Override Preservation & Away-Side Scope Selection (`App.tsx`):**
     - Added `manualOpponentIdRef` and `patchRunWithManualOpponent` so manual Away opponent overrides persist across active `GROUP_STAGE` and knockout fixtures in `tournamentRun`, as well as when kicking off (`handleKickOffMatch`) or simulating (`handleInstantSimMatch`) matches, and clear cleanly only when advancing to the next matchday or starting a new season/campaign.
     - Added a **`🏠 Home` / `✈️ Away` side toggle (`dossierPickerSide`)** inside the **`Select Team & Cup`** dossier modal (`showClubDossierModal`), enabling players to filter competition/confederation scopes (`TEAM_PICKER_SCOPE_OPTIONS`), search, cycle with `◀` / `▶`, or direct-jump to assign either the Home Club or the Away Rival.
  3. **Header & Matchup Pill Fit Polish Across `1024px–1280px+` & Mobile Viewports (`App.tsx`, `uiComponents.tsx`):**
     - Fixed team-name pill line-height and vertical padding (`leading-normal py-0.5`, `min-h-[36px]`, `min-h-[48px]` on mobile) with `min-w-0` / `shrink-0` flex boundaries on Home and Away matchup pills so club names, crests, flags, and OVR badges never clip vertically or overlap.
     - Tightened top navigation spacing in `GameLogoAnimationHeader` (`uiComponents.tsx`) and the live-match header (`App.tsx`)—using compact `gap-1 xl:gap-1.5`, `h-8 sm:h-9`, `w-[114px] xl:w-[124px]` language selector sizing, and responsive label hiding (`hidden 2xl:inline`)—so **`? Help`** and **`FOOTBALL: FANTASTIC FCs`** fit cleanly across `1024px–1280px+` and mobile viewports.
- **Engineering Techniques Introduced / Refined:**
  - Non-destructive tournament fixture patching (`patchRunWithManualOpponent`) paired with `manualOpponentIdRef` override tracking and collision-safe modular index wrapping across `startScreenClubsList`.
  - Responsive flexbox truncation and vertical metric alignment (`leading-normal py-0.5` + `min-w-0` flex children + `shrink-0` badge/button anchors) eliminating ascender/descender clipping and horizontal header crowding across `1024px–1280px+` and mobile breakpoints.

### `v1.6.1 — 2026-11-25` *(Static Hygiene Audit, Dead Import Pruning & Turkish Localization Fix)*
- **Modified Files:** `App.tsx`, `uiComponents.tsx`, `i18nData.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Turkish Goal Commentary Fix (`i18nData.ts`):** Corrected corrupted mixed-script characters in `tr.commentary.goalHome` (`ağlarıสั่น집!` → `ağları sarstı!`).
  2. **Unused Import Cleanup (`App.tsx`, `uiComponents.tsx`):** Removed unused Lucide icon, catalog, helper, and component imports across `App.tsx` and `uiComponents.tsx` with zero behavioral regressions.
- **Engineering Techniques Introduced / Refined:**
  - Full-module cross-reference audit verifying `TEAM_PICKER_SCOPE_OPTIONS`, `InstantLanguageSelect`, `GameLogoAnimationHeader`, `handleCycleHomeClub`, `handleCycleAwayClub`, `patchRunWithManualOpponent`, and `dossierPickerSide` wiring.

### `v1.6.2 — 2026-11-26` *(Smart `"★ Recommended"` Paginated Main Menu Visual Guidance & 22-Language Support)*
- **Modified Files:** `App.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Smart `"★ Recommended"` Next-Action Evaluator (`App.tsx`):**
     - Added `recommendedNextAction` via top-level `useMemo` inspecting live career telemetry so **at most ONE Mode Card** on the Paginated `2×2` Main Menu is highlighted alongside the primary Tier-1 Emerald `PLAY MATCH` CTA, following strict 5-tier priority:
       - **Priority 1 (`15. TROPHIES` / `TROPHY_VAULT`, Page 4):** Claimable achievement milestones (`unlockedAchievementIds` not in `claimedAchievementIds`) → *`Claim Milestone CR`*.
       - **Priority 2 (`13. SPONSORS` / `SPONSORS_PRESS`, Page 4):** Treasury `< 250 CR` with an unsigned eligible sponsor in `SPONSOR_CONTRACTS_CATALOG`, an unclaimed matchday stakeholder action, or no active sponsor → *`Sign Free Sponsor`*.
       - **Priority 3 (`01. SQUAD & XI` / `SQUAD`, Page 1):** Any Starting XI starter with `stamina < 68` or out-of-position familiarity (`FORMATIONS[formation][idx].role !== p.position`) → *`Fix Squad XI`*.
       - **Priority 4 (`03. TRAINING` / `TRAINING_GROUND`, Page 1):** No active pre-match drill selected (`!activeNextMatchDrillId`) → *`Set Match Drill`*.
       - **Priority 5 (`02. TACTICS` / `TACTICS_2026`, Page 1):** Opponent tactic counters user's setup (`tacticalCounterEval.verdict === 'COUNTERED_BY_RIVAL'`) → *`Counter Rival Tactic`*.
  2. **Non-Overlapping Tier-2 Amber-Gold Guidance & Cross-Page Jump Pill (`App.tsx`):**
     - Highlighted the active recommended Mode Card with a Tier-2 Amber-Gold frame (`border-2 border-amber-400`) and a sleek flex header strip (`★ Recommended` + concise action reason) positioned cleanly above `<BentoModePreviewCanvas>` with zero overlap on canvas or title/metric rows.
     - Added an Amber-Gold indicator on the target page's dot pill and a compact 1-tap `★ [Mode]: [Reason] ▸` jump pill (`min-h-[48px]` on mobile) in the Page Control Strip whenever the recommended mode resides on a different page.
  3. **22-Language Localization (`i18nData.ts`, `i18nUiStrings.tsx`):**
     - Added `recommendedBadge`, `recClaimMilestoneCr`, `recSignFreeSponsor`, `recFixSquadXi`, `recSetMatchDrill`, and `recCounterRivalTactic` to `UiTranslationDict` (`EN_UI` + `vi` overrides) and all 21 non-English phrase tuples in `PHRASE_TABLE_21`.
- **Engineering Techniques Introduced / Refined:**
  - Strict Rules-of-Hooks top-level memoized telemetry priority resolver (`recommendedNextAction`) paired with Tier-1 Emerald / Tier-2 Amber-Gold visual hierarchy separation and atomic `<span>★</span>` + localized text splitting for clean `LiveI18nDOMBridge` matching across all 22 languages.

### `v1.8.0 — 2026-11-26` *(Zone 2 Rule-of-3 Simplification: Pure Matchup + Prep + PLAY CTA, Relocated Secondary Match Controls)*
- **Modified Files:** `App.tsx`, `TopUtilityDrawer.tsx`, `uiComponents.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Zone 2 Rule-of-3 Declutter on Main Menu (`App.tsx`):**
     - Removed the redundant `[Scope ▼]` selector (`Scope` remains inside `Select Team & Cup`), the `[🏆 Ranked / 🌿 Casual]` pill, and `[👁️ Peek Pitch]` / `[⚡ Instant Sim]` buttons from Zone 2 so the bar stays an ultra-clean single-line anchor on desktop/tablet.
     - Retained strictly **2 clean anchors** in Zone 2:
       - **Left/Center — Pure Matchup Focus:** `[◀] [Home Flag + Kit + Name + OVR] [▶]` **`VS`** `[◀] [Away Flag + Kit + Name + OVR] [▶]` (preserving independent per-side arrow cycling and 1-tap `Select Team & Cup` opening on either Club badge).
       - **Right — Clean Action Pair (2 buttons total):** Low-contrast dark-slate secondary **`📋 Prep`** button opening Pre-Match Tactical Readiness + oversized bright solid-emerald **`▶ PLAY`** primary CTA button (`min-h-[48px]` touch target on mobile).
  2. **Relocated Secondary Match & Difficulty Controls (`App.tsx`, `TopUtilityDrawer.tsx`, `uiComponents.tsx`):**
     - **Inside `📋 Prep` (`PreMatchBattleReadinessModal`):** Added **`⚡ Instant Sim`** right beside `▶ LOCK IN & KICK OFF MATCH` in the modal footer, and streamlined the modal header toggle into a compact **`🏆 Ranked / 🌿 Casual`** pill.
     - **Inside `⚙️ Settings` (`ConsoleSettingsModal`):** Added explicit **`🏆 Career Mode: Ranked (1x–3.5x) / Stress-Free Casual`** difficulty heading and localized toggles in the Gameplay tab alongside `VAR Frequency` and the Audio Mixer.
     - **Inside `☰` Utility Drawer (`TopUtilityDrawer.tsx`) & `05. Stadium` (`ClubFacilitiesUpgradePanel`):** Added **`👁️ Peek Live Pitch`** directly inside the `☰` popover menu (alongside `Profiles`, `Settings`, `Fullscreen`, and `Help`) and inside `05. Stadium`'s top action bar so players can preview the 2D stadium pitch anytime without cluttering Zone 2.
  3. **22-Language Localization Sync (`i18nData.ts`, `i18nUiStrings.tsx`):**
     - Added and verified `PLAY`, `Prep`, `Peek Live Pitch`, `Instant Sim`, and `Career Mode` across all **22 supported languages** in `LANGUAGES_LIST`, `PHRASE_TABLE_21`, and `UiTranslationDict`.
- **Engineering Techniques Introduced / Refined:**
  - Rule-of-3 visual hierarchy compression reducing Zone 2 interactive elements to Home/Away matchup selectors plus a single secondary (`Prep`) and primary (`PLAY`) action pair, while routing secondary utilities through `<TopUtilityDrawer>` and `<PreMatchBattleReadinessModal>` callbacks with full `useIsMobile()` `48×48px` touch-target parity.

### `v1.9.0 — 2026-11-26` *(Full 16-Mode Audit, Conflict Fixes & Unified Club Prestige + Matchday Progression System)*
- **Modified Files:** `progressionSystem.ts`, `types.ts`, `constants.ts`, `clubsData.ts`, `advisorChatbot.ts`, `i18nData.ts`, `uiComponents.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Unified `Lv. 1–50` Club Prestige Progression (`progressionSystem.ts`, `App.tsx`, `uiComponents.tsx`):**
     - Introduced `progressionSystem.ts` (`getClubPrestigeProgress`, `applyClubPrestigeXp`, `getXpRequiredForPrestigeLevel`) with 5 progressive rank titles (`Grassroots Builder` ➔ `Regional Contender` ➔ `Continental Challenger` ➔ `Elite Title Magnet` ➔ `World Superpower`), granting **`+250 CR` & `+100 Dynasty PTS`** on every level-up (`Lv. 1–50`) and persisted per Career Passport slot (`clubPrestigeXp`).
     - Added crisp, uncluttered **`Club Prestige Lv.[X] • [Title]`** progress bars inside **`15. Trophies`**, **`16. Passport`**, and **`Pre-Match Prep`** without cluttering Zone 1 or Zone 2 top bars.
  2. **Balanced Matchday Prep Gates & Sponsor Contract Lock (`progressionSystem.ts`, `App.tsx`):**
     - Added per-matchday `MatchdayActionsState` gating (`1×` Training Drill in **`03. Training`**, `1×` FootyFeed / Viral Drama reward in **`10. Social`**, `1×` Boardroom Dilemma + **3-match Sponsor Contract Lock** in **`13. Sponsors`**, and `1×` `+120 CR / +35 PTS` 50v50 Dance Pool Rhythm Bonus in **`08. Jukebox`**), automatically refreshed after each match via `advanceMatchdayActionsAfterMatch`.
     - Added clear **`Matchday Prep Ready`**, **`Done Today • Play Match to Refresh`**, and **`Sponsor Locked (X Matches)`** status pills inside **`03. Training`**, **`08. Jukebox`**, **`10. Social`**, and **`13. Sponsors`**.
  3. **4-Tier Milestone Calibration & Live vs. `75%` Instant Sim Payout Pacing (`constants.ts`, `clubsData.ts`, `progressionSystem.ts`, `App.tsx`):**
     - Calibrated all **100 Career Milestones** into 4 graduated reward bands (`MILESTONE_TIER_BANDS` / `MILESTONE_CALIBRATION_TABLE`: **Bronze `150–250 CR`**, **Silver `400–650 CR`**, **Gold `900–1,400 CR`**, **Platinum `2,000–3,500 CR`**).
     - Unified post-match reward calculation (`calculateMatchRewards`) so live-played matches earn **`100%`** payouts (`480 CR` Win / `290 CR` Draw / `170 CR` Loss, `+45 CR/tier` Stadium Gate, `+160/+100/+65` Club Prestige XP, Mascot XP & Legend SP), while Instant Sim scales cleanly to **`75%`** (`INSTANT_SIM_REWARD_SCALE = 0.75`).
  4. **Strict `credits >= cost` Purchase Guards & Post-Match Synchronization (`App.tsx`, `progressionSystem.ts`):**
     - Enforced strict `clubCreditsRef.current >= cost` checks across transfers, facilities, stadium purchases, training camps, recovery, physio, mascots, outfits, and Legend attribute upgrades, updating `clubCreditsRef.current` synchronously to prevent double-spend races.
     - Added `reconcileSquadAndSpecialists` to clear `redCarded` flags post-match and synchronize Squad XI slots, all 5 Set-Piece Specialists (`freeKickTakerId`, `penaltyTakerId`, `leftCornerTakerId`, `rightCornerTakerId`, `captainId`), and Created Legend stats with zero duplicate rows or stat drift.
- **Engineering Techniques Introduced / Refined:**
  - Centralized pure-TypeScript progression & integrity reconciliation module (`progressionSystem.ts`) separating Prestige XP curve math, Matchday action gate lifecycles, `75%` Instant Sim payout scaling, and deterministic Squad/Specialist/Legend state reconciliation from `App.tsx` loop orchestration.

### `v1.10.0 — 2026-11-26` *(Open Team Draft (398 Teams), Free Exhibition vs Cup Fixture Flexibility, Zone 2 🎲/⇄ Micro-Controls & Team-Pill Uncut Fix)*
- **Modified Files:** `TeamDraftModal.tsx`, `TopUtilityDrawer.tsx`, `App.tsx`, `types.ts`, `i18nData.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Open Team Draft Across All 398 Clubs & Nations (`TeamDraftModal.tsx`, `App.tsx`, `types.ts`):**
     - Added the searchable 398-Team Draft Modal (`184` Domestic & Continental Clubs + `214` Calibrated World Nations) with scope filter tabs (`All 398`, `Nations 214`, `Clubs 184`, `Top-Rated 82+ OVR`), dual live `<LiveMiniSceneCanvas>` Home & Away cards, `Quick Kickoff`, and `Lock In & Enter Hub`, persisted via `teamDraftCompleted` per Career Passport slot and accessible anytime from Zone 1, Zone 2, and `<TopUtilityDrawer>`.
  2. **Free Exhibition vs. Cup Fixture Flexibility (`App.tsx`, `TeamDraftModal.tsx`):**
     - Added `freeExhibitionMode` toggle (`⚽ Free Exhibition` vs `🏆 Cup Fixture`) allowing any Club vs. Nation or cross-league exhibition matchup without overwriting official tournament standings, paired with a non-intrusive `⚽ EXH` / `🏆 CUP` indicator badge and descriptive tooltip on Zone 2's `VS` control.
  3. **Zone 2 `⇄` Swap Sides, `🎲` Randomize Matchup & Team-Pill Uncut Fix (`App.tsx`):**
     - Added **`⇄` Swap Sides** (`handleSwapZone2Sides`) and **`🎲` Randomize Matchup** (`handleRandomizeZone2Matchup`) buttons flanking `VS` (`min-h-[34px] min-w-[34px]` on desktop, `min-h-[48px] min-w-[48px]` on mobile) to swap Home/Away or roll a fresh opponent from the active `398/214/184` pool.
     - Updated both Home and Away team pills in Zone 2 to **`min-h-[38px] py-1.5 leading-normal`** (preventing descender clipping on `g, j, p, q, y`) and added a subtle **`▼`** chevron indicator at the end of each clickable pill.
- **Engineering Techniques Introduced / Refined:**
  - Non-destructive `freeExhibitionMode` state gating inside `handleKickOffMatch`, `handleInstantSimMatch`, and `completeMatchday`, plus cross-pool opponent preservation across `handleSwapZone2Sides` and `handleRandomizeZone2Matchup` with full `useIsMobile()` `48×48px` touch-target parity.

### `v1.11.0 — 2026-11-26` *(Zero-Scrollbar Pagination Architecture & Team Draft Uncut Card Polish)*
- **Modified Files:** `TeamDraftModal.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Zero-Scrollbar Pagination Architecture (`TeamDraftModal.tsx`, `App.tsx`):**
     - Replaced all `overflow-y-auto`, `overflow-x-auto`, and `overflow-auto` scroll containers across `TeamDraftModal.tsx` and `App.tsx` with clean zero-scrollbar pagination and viewport-locked flex layouts (`overflow-hidden touch-none`).
     - Added paginated `8`-card grid views (`8` team cards per page) in `TeamDraftModal.tsx` with `◀` / `▶` navigation buttons and `Page X/Y` indicator, plus paginated modals and lists across `Select Team & Cup`, `Profiles`, `Advisor`, `Help`, `Pre-Match Prep`, `Halftime`, and `Post-Match`.
     - Injected global zero-scrollbar CSS rules (`zero-scrollbar-global-style` in `App.tsx`) enforcing `overflow: hidden`, `overscroll-behavior: none`, `scrollbar-width: none`, `-ms-overflow-style: none`, and `::-webkit-scrollbar { display: none }`.
  2. **Team Draft Uncut Card Polish (`TeamDraftModal.tsx`):**
     - Fixed vertical text clipping inside `TeamDraftModal.tsx` dual Home/Away preview cards and team grid cards using generous `min-h` sizing paired with `leading-normal` padding so all team names, country flags, and OVR badges render cleanly without ascender/descender truncation.
- **Engineering Techniques Introduced / Refined:**
  - Deterministic slice-based client pagination (`8` cards/page with `◀` / `▶` steppers and `Page X/Y` bounds clamping) paired with global `zero-scrollbar-global-style` stylesheet injection and `min-h` + `leading-normal` typography guards preventing vertical clipping inside viewport-locked modal containers.

### `v1.12.0-step1 — 2026-11-27` *(32-Drill Live-Match Classification & Mastery Data Model)*
- **Modified Files:** `types.ts`, `constants.ts`, `clubsData.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Drill Execution & Mastery Domain Model (`types.ts`):**
     - Added `DrillExecutionMode` (`'match_live' | 'passive_prep'`), `DrillTriggerZone` (`'build_up' | 'final_third' | 'wing_byline' | 'high_press' | 'defensive_line' | 'set_piece' | 'box_defense' | 'off_pitch'`), `DrillTriggerCondition` (`'pressured_midfield' | 'high_line_sprint' | 'wide_final_third' | 'ball_lost_opp_half' | 'rival_through_pass' | 'box_cutback_zone' | 'attacking_free_kick' | 'attacking_corner' | 'penalty_moment' | 'gk_1v1_rush' | 'pre_match_passive'`), `DrillSlotCategory` (`'attack' | 'defense' | 'set_piece' | 'conditioning'`), `ActiveDrillExecutionEvent`, `DrillMasteryMap`, and canonical `TrainingDrill` / `TrainingDrillId` / `TrainingCategoryId` interfaces.
     - Extended `CareerProgressionSnapshot` and `ProfileSlotSummary` with `autoExecuteDrills?: boolean` (default `true`), `activeMatchDrillIds?: string[]` (up to `3` match loadout slots: `1 attack`, `1 defense`, `1 set_piece`), and `drillMastery?: DrillMasteryMap`.
  2. **Honest 32-Drill Classification & Mastery Helpers (`constants.ts`, `clubsData.ts`):**
     - Consolidated the authoritative 32-drill `TRAINING_DRILLS` catalog in `constants.ts` (with `clubsData.ts` aliasing `TRAINING_DRILLS_12_CATALOG`, `TrainingDrill12Spec`, and `TrainingDrill12Id` cleanly with zero circular dependencies).
     - Classified **27 on-pitch tactical drills** as `'match_live'` across `'attack'` (`14`: `#1, #3–#10, #19, #21, #22, #27, #28`), `'defense'` (`8`: `#11, #12, #14, #15, #23, #24, #26, #29`), and `'set_piece'` (`5`: `#2, #13, #20, #25, #32`), and **5 off-pitch conditioning/recovery/scouting/lab drills** (`#16 Marathon Conditioning`, `#17 Ice-Bath Hydro-Recovery`, `#18 Video Room Anti-Meta`, `#30 Plyometric Sprint Lab`, `#31 Cryotherapy & Physio Clinic`) as `'passive_prep'` (`'conditioning'`, `'off_pitch'`, `'pre_match_passive'`), each with a concise `passivePerkLabel`.
     - Added `DEFAULT_ACTIVE_MATCH_DRILL_IDS` (`['DRILL_08_ENGANCHE_10', 'DRILL_26_6SEC_HUNTING_PACK', 'DRILL_25_SET_PIECE_TRAIN']`), `getDrillMasteryLevel(xp)` (`0–2 → Lv.1`, `3–6 → Lv.2`, `7+ → Lv.3`), and `isMatchLiveDrill(drill)` helpers.
- **Engineering Techniques Introduced / Refined:**
  - Acyclic `types.ts` ← `constants.ts` ← `clubsData.ts` dependency layering eliminating duplicate drill catalog literals while preserving full backward compatibility for `TrainingDrill12Spec` / `TRAINING_DRILLS_12_CATALOG` consumers.

### `v1.12.0-step2 — 2026-11-27` *(Live Pitch Situational 32-Drill AI Engine, 1.5s Corner Broadcast Callout & Post-Match Drill Mastery Telemetry)*
- **Modified Files:** `PitchCanvas.tsx`, `App.tsx`, `types.ts`, `progressionSystem.ts`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Situational Pitch AI Trigger Engine (`PitchCanvas.tsx`):**
     - Added exported `<PitchCanvas>` component accepting `autoExecuteDrills`, `activeMatchDrillIds`, `drillMastery`, and `onDrillExecuted`.
     - Strictly filters to `'match_live'` drills (`isMatchLiveDrill`, never firing `'passive_prep'` drills on the pitch) and enforces a natural `~9` match-minute / `~6.5s` real-time cooldown (`realCooldownSec`), prioritizing `activeMatchDrillIds` (`~72%` weight) alongside matching mastered `'match_live'` drills (`~28%` weight).
     - Never triggers during VAR reviews, Behind-the-Taker Set-Piece aiming, Halftime modals, Hero Moment freezes, or Goal Celebrations.
     - Implemented live situational pitch matchers & canvas effects (`stepSituationalPitchDrills`, `drawPitchDrillEffects`):
       - `pressured_midfield`: One-Touch 1-2 Wall Pass / Rondo / Diagonal Switch (`fast cyan pass line` + runner burst past marker).
       - `high_line_sprint`: Automatic Through-Ball Lead Pass (`[T]` lane + sprint burst).
       - `wide_final_third` & `box_cutback_zone`: Automatic 3D-Arc Whipped Cross (`ballZ` arc + Header/Volley duel), Zone-14 Cutback (`fast cyan pass line`), or Compact Back-4 Pendulum shift.
       - `ball_lost_opp_half`: 6-Second Counter-Press Trap (`nearest 2–3` home stickmen sprint aggressively toward carrier with faint amber press rings).
       - `rival_through_pass`: Synchronized Offside Step-Up / Compact Low-Block alignment feeding directly into the real-time Offside engine.
       - `gk_1v1_rush`: Sweeper-Keeper 1v1 Rush off the goal line to close the angle.
       - `attacking_free_kick` / `attacking_corner` / `penalty_moment`: Applies trained set-piece Mastery bonus (`Lv.1: +5%`, `Lv.2: +10%`, `Lv.3: +15%`) via `triggerSetPieceMatchDrill`.
  2. **Minimalist `1.5s` Corner Broadcast Callout (`PitchCanvas.tsx`):**
     - Renders a sleek translucent pill (`rgba(15, 23, 42, 0.88)` + emerald/amber border) in the top-left corner of the pitch (`drawDrillCornerBroadcastCallout`) displaying `⚡ DRILL • Lv.[1/2/3]: [Drill Name]` with smooth fade-out and zero match interruption.
  3. **Career State, Persistence, Mastery & Post-Match Prestige Telemetry (`App.tsx`, `progressionSystem.ts`, `types.ts`, `i18nData.ts`, `i18nUiStrings.tsx`):**
     - Added & persisted `autoExecuteDrills` (`true`), `activeMatchDrillIds` (`DEFAULT_ACTIVE_MATCH_DRILL_IDS`), and `drillMastery` (`DrillMasteryMap`) across `SavedCareerState` and all 50 `ProfileSlotSummary` slots.
     - Tracked per-match `drillsExecutedCount` and `executedDrillCounts` (reset cleanly at kickoff), incremented `drillMastery[event.drillId]` organically on every live execution (`Lv. 1 → Lv. 2 → Lv. 3`), awarded `Math.min(30, drillsExecutedCount * 6)` Club Prestige XP in `calculateMatchRewards` (zero CR flooding), displayed **`⚡ Drills Executed: X`** in the Full-Time Post-Match Report telemetry, and added 22-language translations for `Drills Executed`.
- **Engineering Techniques Introduced / Refined:**
  - Ref-synchronized `<PitchCanvas>` wrapper + zero-pause `stepSituationalPitchDrills` state machine coupled with screen-space `1.5s` alpha-faded corner broadcast callouts and deterministic set-piece mastery bonus injection (`drillMasteryBonus`).

### `v1.12.0 (Complete) — Automatic Match-Applicable 32-Drill System (3-Slot Loadout, Auto-Execute Toggle, Lv.1–3 Mastery & 22-Language/Docs Sync)` *(2026-11-27)*
- **Modified Files:** `types.ts`, `constants.ts`, `clubsData.ts`, `PitchCanvas.tsx`, `App.tsx`, `progressionSystem.ts`, `uiComponents.tsx`, `UIWidgets.tsx`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **22-Language Match Drill & Mastery Localization (`i18nData.ts`):**
     - Added full translations across all **22 languages** (both `LANGUAGES_LIST[i].ui` and `PHRASE_TABLE_21`) for: `Auto-Execute Match Drills`, `Match Loadout (3 Slots)`, `Live Pitch Drill`, `Passive Prep Bonus`, `Equip Match Drill`, `Equipped`, `Mastery Lv.`, `Attack Slot`, `Defense Slot`, `Set-Piece Slot`, and `Auto-Best Loadout`.
  2. **Master Guide Help Synchronization (`UIWidgets.tsx`):**
     - Updated `HELP_MASTER_GUIDE_SLIDES` (`02. Live Match Controls` & `03. Training`) to document **Auto-Execute Match Drills** executing your 3-slot `'match_live'` Attack/Defense/Set-Piece patterns automatically on the pitch with `Lv. 1–3` Mastery alongside the 5 `'passive_prep'` conditioning/recovery perks.
  3. **Complete 32-Drill Automatic Match-Applicable System (`v1.12.0`):**
     - Unifies **Step 1** (`'match_live'` vs `'passive_prep'` data classification & `Lv. 1–3` Mastery curves), **Step 2** (live pitch situational AI trigger engine, `1.5s` corner broadcast callouts & Post-Match Drill Mastery/Prestige telemetry), and **Step 3** (3-slot Attack/Defense/Set-Piece Match Loadout, Auto-Execute toggle, `Auto-Best Loadout`, `Lv. 1–3` Mastery badges, and full 22-language & living docs synchronization).
- **Engineering Techniques Introduced / Refined:**
  - Complete end-to-end synchronization across localization dictionaries (`LANGUAGES_LIST` + `PHRASE_TABLE_21`), interactive tutorial slides (`HELP_MASTER_GUIDE_SLIDES`), and the three mirrored `README_ANTIGRAVITY.md` architecture ledgers.

### `v1.13.0 — 2026-11-27` *("Attack as One, Defend as One" Collective Block AI & Striker Offside-Line Awareness)*
- **Modified Files:** `PitchCanvas.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Dynamic Ball-Driven Team Block Shift (`computeCollectiveBlockAnchor` in `PitchCanvas.tsx`):**
     - Replaced static formation anchor offsets so all 10 outfield players per team (`HOME` and `AWAY`) shift smoothly together as a compact tactical accordion driven by **ball position (`ballNormX`, `ballNormY`)**, **possession state (`possessionTeam`)**, and **tactical sliders/styles** (`mentality`, `pressingLine`, `buildUpWidth`, `fullBackRole`, `lineHeight`, `pressTrigger`, `timeWasting`):
       - **Out of Possession (*Defend as One*):** Compresses vertical team length to `~26%–34%` of the pitch (`blockSpan`), dropping strikers cleanly back into the midfield screening/pressing zone near the ball or rival deep-lying playmaker rather than camping 25 yards offside.
       - **Building Up in Own Half:** Midfielders and forwards check back toward the ball to form short triangles and clean passing lanes, pulling defenders out before spinning in behind.
       - **Attacking in Final Third (*Attack as One*):** Defenders and midfielders step up *together* toward midfield and the box edge (`rest-defense`), keeping all three lines tightly connected.
     - **Lateral Ball-Side Shift (`blockShiftY`):** Shifts all 10 outfielders subtly toward the ball's flank (`(teamBallY - 0.5) * 0.22`) with horizontal width compression (`0.86x`) when defending, protecting ball-side corridors while leaving far-side space open for realistic diagonal switches.
  2. **Coordinated 1-Presser + Cover Defending (`computeCoordinatedMoveTarget` in `PitchCanvas.tsx`):**
     - The closest defending outfielder (`isPrimaryPresser`) actively closes down the ball carrier, while the second-closest defender (`isCoverDefender`) holds a goal-side cover shadow / passing-lane block (`Gegenpress` adds aggressive trap closing), and midfield teammates screen nearby unmarked rivals while keeping aligned defensive/midfield lines.
  3. **Striker Offside-Line Awareness & Timed Diagonal Shoulder Runs (`getSecondLastDefenderX`, `computeCollectiveBlockAnchor`):**
     - Computes each team's live **second-last-defender `offsideLineX`** every frame (`getSecondLastDefenderX`).
     - **Hold Onside by Default:** Attacking forwards and wingers automatically clamp onside (`1.8%–3.3%` behind `offsideLineX`) when ahead of the halfway line and ball, hovering along the last defender's shoulder and weaving laterally for passing angles instead of camping offside.
     - **Timed "Beat the Line" Sprint Windows:** Grants staggered `1.1s–1.4s` diagonal shoulder-break sprint windows *only when a teammate carrier is facing forward ready to thread a pass*—producing authentic occasional tight offsides (`~2–4` per match + VAR millimeter checks) instead of constant offside whistles.
  4. **Smart Pass-Target Filtering for AI Carriers (`evaluatePassReceiverOffsideRisk` in `PitchCanvas.tsx`, wired into `App.tsx`):**
     - Inspects candidate receivers and projected through-ball lead coordinates against the live `offsideLineX` in open-play passing, `triggerLiveThroughBall`, and automated situational drills (`stepSituationalPitchDrills`), strongly preferring clean onside teammates (or safe check-back/lateral recycling when pressured) and rejecting clearly offside runners (`> ~1.4m` beyond the line).
- **Engineering Techniques Introduced / Refined:**
  - Symmetric team-relative coordinate normalization (`teamBallX`, `teamBallY`, `teamOppDefLineX`) enabling unified 3-phase accordion block compression, Law-11 `offsideLineX` clamping, and pass-risk utility filtering across both `HOME` and `AWAY` 11-player AI blocks at 60 FPS.

### `v1.14.0-step1 — Copyright & Trademark Sweep: 24 Tournaments, Leagues & Confederations` *(2026-11-27)*
- **Modified Files:** `constants.ts`, `clubsData.ts`, `tournamentEngine.ts`, `i18nData.ts`, `i18nUiStrings.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **24 Tournaments, Leagues & Confederations Clean-Room Naming Sweep:**
     - Standardized all 24 tournament display names, short labels, final-stage labels, league scope pickers, achievement descriptions, localization labels, and architecture documentation to 100% original fictional competition titles (`Global World Nations Cup`, `World Club Intercontinental Cup`, `Olympic Summer U-23 Gold Medal`, `Continental Champions Super Trophy`, `European Nations Championship`, `South American Continental Crown`, `African Continental Nations Cup`, `Asian Nations Shield`, `North & Central American Summit Cup`, `Southeast Asian Unity Cup`, `Arab & Gulf Nations Cup`, `European Elite Club Cup`, `European Continental Trophy`, `European Conference Shield`, `South American Frontier Club Cup`, `Asian Elite Club Cup`, `African Club Super Cup`, `English Top-Flight First Division`, `Iberian Top-Flight League`, `Italian Peninsula First Division`, `German First Division`, `French National First Division`, `Brazilian National First Division`, `Historic English Knockout Cup`).
     - Preserved all 24 tournament IDs (`GWC`, `WCI`, `OLY`, `FIN`, `ENC`, `CAC`, `AFN`, `ANC`, `NGC`, `ASE`, `AGN`, `EEC`, `ECT`, `ECS`, `SAL`, `AEC`, `ASC`, `ENG1`, `ESP1`, `ITA1`, `GER1`, `FRA1`, `BRA1`, `EKC`), structures, team counts, and all 24 media assets unchanged.

### `v1.14.0-step2 — Copyright & Publicity Rights Sweep: 398 Teams, Players/Coaches, 75 Armory Items, Match Balls, Mascots, 24 Sponsors & FootyFeed` *(2026-11-28)*
- **Modified Files:** `constants.ts`, `clubsData.ts`, `scenariosBank.ts`, `advisorChatbot.ts`, `i18nData.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Step 2A — Core Clubs, Squads, Armory, Match Balls, Mascots & Benchmarks (`constants.ts`, `clubsData.ts`):**
     - Audited and sanitized all **398 playable teams** (`184` original fictional clubs & stadiums + `214` world nations), **60 global transfer stars** + **24 youth wonderkids**, **15 benchmark hall-of-fame coaches**, **50 head coach couture styles**, **75 Locker Room Armory items** (`25` shirts, `25` boots, `25` accessories), **10 custom match balls**, **50 non-humanoid mascots**, **32 tactical philosophies**, and **20 Jukebox tracks** (preserving all IDs and all 24 media assets).
  2. **Step 2B — Social Feeds, Viral Scenarios, Heat Talks, Sponsors, Advisor & 22-Language UI Strings (`scenariosBank.ts`, `advisorChatbot.ts`, `i18nData.ts`):**
     - Verified `scenariosBank.ts` (`55+` `FootyFeed` threads, `50` viral scenarios, `32` pre-match heat talks, `24` boardroom dilemmas, `12` dynasty legacies) and replaced remaining real-world echoes (`@SkySpiderCam` → `@AerialSpiderCam`, `"Steven Seagull"` → `"Captain Gulliver"`, `Titanic Flute Edits` → `Dramatic Flute Edits`), keeping all fictional sponsor brands (`VoltEdge`, `AeroStrike`, `NovaDrive`, `ApexCore`, `HyperStream`, `QuantumWave`, `SkyDynasty`, `ChronosRoyale`, `LuminaPulse`) and IDs intact.
     - Verified `advisorChatbot.ts` telemetry & advice strings are 100% clean-room original IP.
     - Sanitized `i18nData.ts` across all **22 languages**, removing national-team nickname echoes (`ALLEZ LES BLEUS !` → `ALLEZ LES CHAMPIONS !`), real club/league handle echoes (`@KLeagueTactics` → `@TacticsArenaKR`, `HIER REGIERT DERCLUB!` → `HIER REGIERT DAS TEAM!`), real manager references (`Cruijffiaanse Logica` → `Totaalvoetbal Logica`), and normalizing `PHRASE_TABLE_21` (`ko` & `hi` competition labels) to `Global Cups`.

### `v1.14.0-step3 — Copyright & IP Sweep: 20 Jukebox Track Metadata, Commentary Bank & 22-Language Localization` *(2026-11-28)*
- **Modified Files:** `constants.ts`, `commentaryBank.ts`, `i18nData.ts`, `uiComponents.tsx`, `UIWidgets.tsx`, `PitchCanvas.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Step 3A — 20 Jukebox Track Metadata & Dual-Commentator Bank (`constants.ts`, `commentaryBank.ts`):**
     - Audited and sanitized metadata titles, artist credits, descriptions, and chorus lyrics across all **20 Studio Soundtrack tracks** (`JUKEBOX_TRACKS` `#1–#20`) while keeping all 20 audio file paths and IDs unchanged.
     - Audited and sanitized the **1,140+ Leo & Max dual-commentator exchanges** (`commentaryBank.ts`) across all 22 languages for clean-room originality.
  2. **Step 3B — 22-Language Localization & UI Components (`i18nData.ts`, `uiComponents.tsx`, `UIWidgets.tsx`, `PitchCanvas.tsx`):**
     - Sanitized `i18nData.ts` across all **22 languages**: replaced `Joga Bonito` / `JOGA BONITO!` / `#JogaBonito` in Portuguese (`pt`) with `Arte da Bola` / `ARTE DA BOLA!` / `#ArteDaBola`; replaced `Grande Calcio` / `Calciomercato` / `#Calcio2026` in Italian (`it`) with `Grande Spettacolo` / `Mercato Giocatori` / `#GrandeGioco2026`; and updated `PHRASE_TABLE_21['top-flight leagues']` Spanish (`es`) entry from `Ligas de Primera División` to `Ligas de Máxima Categoría`, preserving all 22 language keys and structures.
     - Sanitized `uiComponents.tsx`: replaced `FootyX` / `FOOTYX` spotlight labels and flex-share CTA with `FootyFeed` / `FOOTYFEED`, replaced real-world aircraft/agency joke references (`Boeing 747`, `NASA`, `International Space Station`) in `SocialMediaFanFeed` with original stadium banter (`double-decker team bus`, `orbital radar`, `Space Station`), and replaced real-venue/award references (`Wembley`, `Lusail`, `Ballon d'Or`) in `STADIUM_ARCHITECTURAL_SCOPE_META[5]` and canvas comments with original clean-room labels (`Grand National`, `Archway`, `Sovereign-Style`, `Golden Trophy`).
     - Sanitized `UIWidgets.tsx`: updated `HELP_MASTER_GUIDE_SLIDES` Slide `#10` (`ASEAN Cup` → `Southeast Asian Unity Cup`) and cleaned up `drawLuxuryTournamentCup` switch-case comments (`CAC`, `NGC`, `ASE`, `ESP1`, `ITA1`, `FRA1`, `BRA1`) to match the clean-room competition titles.
     - Audited `PitchCanvas.tsx` in full and verified zero remaining copyrighted, trademarked, or real-world brand/venue/competition references.

### `v1.15.0 — 2026-11-28` *(Live 2D Match Scoring Bottleneck Fix, Box Penetration, Shot Placement & Goalkeeper/Block Calibration)*
- **Modified Files:** `PitchCanvas.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **Root-Cause Fixes & Live Match Balance Changes:**
  1. **Eliminated Multi-Frame Goalkeeper Save Re-Roll & Telepathic Tracking (`App.tsx`):**
     - Fixed a critical bug where `gk.actionCooldown` was only assigned on successful saves, allowing goalkeepers to re-roll `65%–80%` save checks for 5–6 consecutive frames as shots crossed their reach radius. Added monotonic `ball.shotToken` and `lastCheckedShotToken` single-roll guards plus `0.45s` `actionCooldown` on failed saves.
     - Replaced instant `ball.targetY` tracking on `slotIndex === 0` keepers with realistic lagged ball-path anticipation (`ball.y + ball.vy * 0.085` on active shots; `0.68` lateral tracking otherwise) and `gkReactScale` (`0.72` during shots, `0.85` otherwise), calibrated GK reach to `28px` (`32px` with GK/Psychic traits, `~3.5%–4.0%` of pitch height), tightened post clang tolerance (`4.5px`), and introduced `~42%` parry rebounds into the danger zone (`mc.shotGlobalCooldown = 0.22`) alongside corner tips and catches on hard-driven shots.
  2. **Single-Check Defender Shot Blocks & Dribble Shield Poise (`App.tsx`):**
     - Tightened defender shot-block radius from `19px` to `12.5px` with a forward-cone ray filter, per-shot `lastCheckedShotToken` gating, and `0.65s` `actionCooldown` to eliminate multi-frame auto-blocks.
     - Excluded active shots (`!ball.isShot`) from the general `tackleRadius` ball-acquisition check so shots in flight are evaluated solely by the `12.5px` defender block check and goal-line-bounded (`PITCH_BOUNDS.left - 2 .. PITCH_BOUNDS.right + 2`) goalkeeper save check rather than being trapped 100% mid-flight, and cleared `ball.isShot = false` on woodwork rebounds, wide-miss rebounds, and low-velocity stops (`< 110 px/s`).
     - Added `0.48s` `dribbleProtectTimer` (`+18` dribble shield) on ball reception/tackles, `+16` `inScoringZone` poise inside `290px` of goal, and `0.95s` failed-tackle recovery cooldowns to reduce midfield turnover spam.
  3. **Final-Third Shooting Range, Frame-Rate-Independent Passing & Corner Placement (`App.tsx`):**
     - Expanded `baseShootRange` to `358px` (`~24%` of pitch width; `385px` for `DIRECT`/`ALL_OUT_ATTACK`), widened `isInsideBox` to `238px` (`255px` Legend), added geometric `shotLaneBlocked` ray checks, raised frame-rate-independent `shootRatePerSec` (`5.4` clear box / `8.5` close range `<150px`), reduced `mc.shotGlobalCooldown` to `1.15s` (`0.95s` Legend), increased shot velocity (`1.04x` `ballShotSpeed` with `Math.pow(0.62, simDt)` shot friction), and aimed shots into the top/bottom corners away from the goalkeeper.
     - Converted `basePassChance` from raw per-frame probability into frame-rate-independent `passRatePerSec * simDt` (`<= 0.42`), dialed down passing inside clear shooting lanes, added `+120` `boxCutbackBonus` for runners inside `245px` of goal, and cleared `ball.isShot = false` when wide misses rebound off the endline.
  4. **Final-Third Box Penetration & Law-11 Pass Risk Calibration (`PitchCanvas.tsx`):**
     - Increased final-third block progression in `computeCollectiveBlockAnchor` (`blockBackX` up to `0.54`, `blockSpan` up to `0.41`), added explicit penalty-spot (`0.865–0.925`) and back-post (`0.825–0.905`) penetration runs when `teamBallX >= 0.68`, reduced default `safeOnsideMargin` to `1.1%–2.0%`, and centered final-third ball-carrier drives in `computeCoordinatedMoveTarget`.
     - Fixed `evaluatePassReceiverOffsideRisk` so onside forwards holding near the defensive line (`receiverOverPx <= -3 && leadOverPx <= 52`) receive `+145` to `+195` priority instead of `-300`, while marginal shoulder runs (`<= 18px`) remain viable on timed sprints (`+45`) and backward/lateral recycling is dialed down (`40 / -35`).
- **Engineering Techniques Introduced / Refined:**
  - Monotonic `shotToken` / `lastCheckedShotToken` single-evaluation state gating across defender block and goalkeeper save checks, eliminating multi-frame RNG compounding in 60 FPS continuous collision loops.
  - Time-normalized (`ratePerSec * simDt` and `Math.pow(coeff, simDt)`) AI decision rates and ball drag decoupling `1x/2x/4x` match-speed scoring consistency from frame delta variance.

### `v1.16.0 — 2026-11-28` *(Anti-Swarm Formation Spacing & Strict 1-Presser AI — Eliminated 10-Player Midfield Clumping)*
- **Modified Files:** `PitchCanvas.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **Root-Cause Fixes & Tactical Spacing Improvements:**
  1. **Strict Role-Based Ball Chasing (`MAX 1` Chaser Per Team via `assignTeamBallRoles` & `computeCoordinatedMoveTarget` in `PitchCanvas.tsx`):**
     - Eliminated the `165px` loose-ball swarm where every nearby outfielder on both teams sprinted directly onto `(ballX, ballY)` during passes and rebounds.
     - **Defending Team (Without Ball):** Strictly **ONE (`1`)** designated outfielder (`primaryId`, selected by distance + tactical zone fit) presses the ball carrier; optionally **ONE (`1`)** nearby cover midfielder/defender (`coverId`) shades **`~68–78px` (`65–85px`)** away in the goal-side passing lane; **ALL OTHER `8` OUTFIELDERS** remain strictly anchored to their shifted formation lane `(anchorX, anchorY)`.
     - **Attacking Team / Loose Ball:** Strictly **ONE (`1`)** player (`ballOwnerId` or `1` designated chaser on loose balls) approaches the ball. Added a **`76px` Carrier Exclusion Zone (`minCarrierSpacing`)** so attacking teammates peel outward into open wings, half-spaces, and diagonal passing options rather than crowding the ball carrier.
     - Updated `stepSituationalPitchDrills` (`ball_lost_opp_half`) so counter-pressing dispatches strictly `1` presser onto the ball and `1` cover player `~74px` away in the goal-side lane instead of clumping 3 pressers onto one spot.
  2. **Full-Pitch Width (`Y: 14%–86%`), Gentle Lateral Shift (`~10–12%`) & Teammate Separation Force (`PitchCanvas.tsx`, `App.tsx`):**
     - Replaced `0.22–0.24` lateral compression in `computeCollectiveBlockAnchor` with a gentle **`10%–12%`** `blockShiftY`, expanded `widthScaleMap` (`0.92–1.16`, defending `0.96`), enforced wide-flank width anchors (`Y: 14%–86%`) for wingers/wing-backs, and expanded block depth (`blockSpan: 0.34–0.49`) so strikers stay poised ahead of midfield instead of collapsing into the center circle.
     - Added `applyTeammateSeparationAndSpacing(players, ball.ownerId, simDt, 52)` enforcing a **`52px` minimum teammate separation** with a gentle restoring force toward each player's own formation lane.
  3. **Clean Midfield-to-Final-Third Line Breaking (`App.tsx`):**
     - Added `openGrassBreakBonus` (`+48` to `+115`) in pass-target scoring for wide wingers and forwards holding `>= 50–68px` of open grass ahead of midfield, and reduced unpressured open-grass passing frequency (`0.95/s`) so wide receivers carry into open turf (`50–90px` clear) to whip crosses, thread through balls, or shoot cleanly on goal.
- **Engineering Techniques Introduced / Refined:**
  - Deterministic role-partitioning (`assignTeamBallRoles`), goal-side cover-lane projection (`66–85px` exclusion clamp), `76px` attacking carrier exclusion zone, and pairwise `52px` same-team repulsion with lane restoration running at 60 FPS.

### `v1.17.0 — 2026-11-28` *(Symmetric Match Balance & Competitive Rival AI — Balanced GK Saves + Decisive Away Finishing, Eliminating 10-0 Blowouts)*
- **Modified Files:** `PitchCanvas.tsx`, `App.tsx`, `clubsData.ts`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`
- **Root-Cause Fixes & Symmetric Match Balance Changes:**
  1. **Eliminated Double-Counted Home Buff Stacking (`clubsData.ts`, `PitchCanvas.tsx`, `App.tsx`):**
     - Separated Home & Away ball speeds (`homePassSpeed` / `awayPassSpeed`, `homeShotSpeed` / `awayShotSpeed`) so Away no longer shares or loses out against Home's stacked multipliers, and damped Home's combined OVR, Coach, Stadium, Drill, and Counter-System bonuses (`dampMult` + clamped `[0.88, 1.18]` envelopes) so tactical choices deliver a realistic `+10–18%` edge instead of `2.0x` arcade speed/shooting blowouts.
     - Calibrated `ovrFactor` in `calculateTeamSynergyBreakdown` (`0.80` to `1.05` across `55–95` OVR) and `homeTacticalBridgeMult` (`0.93` to `1.12`) alongside `computeLiveMatchChallengeModifiers` (`casualPressScale = 0.94`).
  2. **Symmetric Tackling, Dribble Shielding & Hero Moment Calibration (`App.tsx`, `PitchCanvas.tsx`):**
     - Applied `awaySuperpowerTackleMult` symmetrically to Away defenders' `tackleScore`, damped Home's `tackleRadius` (`clamp(..., 0.92, 1.12)`), increased post-reception/tackle `dribbleProtectTimer` to `0.56s` (`+18` poise inside `310px` of goal), and adjusted `stepSituationalPitchDrills`'s `box_cutback_zone` defense so only 3 nearby defenders shift into a staggered goal-side line rather than pulling 6 players directly onto the Away ball carrier.
     - Capped Freeze-Frame Hero Moments to max `2` per match on true 1v1 breakaways (`<= 1` defender ahead, `26–32s` cooldown) and tuned `handleResolveHeroMoment` conversion thresholds (`0.48–0.76`) so matches remain competitive.
  3. **Decisive Away AI Attacking & Counter-Attacking Intelligence (`PitchCanvas.tsx`, `App.tsx`):**
     - Added `stepAwayCompetitiveAttackAI` (`awayAttackCooldownSec`) so Away (`!isHome`) executes decisive wide 3D-arc wing crosses, box cutbacks to the penalty spot, incisive through balls behind Home's defensive line, and pressured midfield forward releases with matching `1.10x` `sprintBurstTimer` counter bursts when winning the ball.
     - Aligned `baseShootRange` (`358px` / `385px` for direct/attacking philosophies on both teams), corner-aimed finishing away from the goalkeeper, and `mc.shotGlobalCooldown` (`2.15s` / `1.8s` Legend) for authentic `~8–14` combined shots per match.
  4. **Fair Skill-Weighted Goalkeeper Save Curve (`App.tsx`):**
     - Recalibrated `saveProb` for BOTH Home and Away goalkeepers on a fair `gkRating` curve (`0.62 + ((gkRating - 75) / 100) * 0.36`, clamped `[0.38, 0.78]`, `psychicReach = 31–34px`, `gkReactScale = 0.80/0.90`) with balanced corner/power/1v1 penalties so `~62–68%` of shots on target are saved or parried while sharp 1v1s, far-corner strikes, headers, and box rebounds beat both keepers for realistic `2-1`, `3-2`, `1-1`, and `1-2` scorelines.
- **Engineering Techniques Introduced / Refined:**
  - Symmetric team-scoped `homeShotSpeed`/`awayShotSpeed` and `homePassSpeed`/`awayPassSpeed` evaluation with `dampMult` multiplicative compression, paired with `stepAwayCompetitiveAttackAI` counter-attacking state transitions and balanced GK save-probability curves.

### `v1.18.0-step1 — 2026-12-06` *(Bottom Hover Menu Guide System — Core Bar, Delegated Hover/Focus Engine & Settings Toggle)*
- **Modified Files:** `hoverGuideData.ts`, `HoverGuideBar.tsx`, `types.ts`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Outcome-First Hover Guide Registry & Resolver (`hoverGuideData.ts`):**
     - Added `HoverGuideEntry`, `ResolvedHoverGuide`, `SCREEN_IDLE_GUIDES` (covering `HOME`, `TEAM_DRAFT`, `SQUAD`, `TACTICS`, `TRAINING`, `TRANSFERS`, `STADIUM`, `SOCIAL`, `SPONSORS`, `MASCOTS`, `TOURNAMENT`, `JUKEBOX`, `ARMORY`, `COACH`, `LEGEND`, `STATS`, `TROPHIES`, `PASSPORT`, `MATCH`, `SETTINGS`, `SELECT_TEAM`, `CELEBRATIONS`, and `WORLD_ATLAS`), `HOVER_GUIDE_REGISTRY` (core navigation & Step-1 baseline keys `nav_home`, `nav_prev_page`, `nav_next_page`, `nav_play`, `nav_prep`, `nav_swap_sides`, `nav_randomize`, `nav_open_drawer`, `settings_hover_guide`, `team_draft_next`, `team_draft_prev`, `team_draft_skip`, `team_draft_lock`, `team_draft_kickoff`), and `resolveHoverGuideFromElement(el, activeScreenKey)` supporting both `[data-guide-text]` inline overrides and `[data-guide]` registry lookups with automatic idle fallback.
  2. **Delegated Hover/Focus Engine & Docked Bottom Guide Bar (`HoverGuideBar.tsx`):**
     - Implemented `useDelegatedHoverGuide(activeScreenKey, enabled)` attaching `onPointerOver`, `onPointerLeave`, `onFocus`, and `onBlur` to a single wrapper container for zero per-button listener overhead across mouse hover, keyboard/D-Pad focus, and touch selection.
     - Built `<HoverGuideBar>` (`shrink-0 w-full min-h-[46px] sm:min-h-[50px] py-2 px-3 sm:px-4`) with high-legibility `text-sm sm:text-[15px]` outcome copy, emerald/amber badge pill, and integrated `@2026. Developed by MrLuke1618.` credit without layout shift or scrollbars.
  3. **Console Shell Integration, Persistence & Settings Toggle (`App.tsx`, `types.ts`):**
     - Added `hoverGuideEnabled?: boolean` (default `true`) to `CareerProgressionSnapshot`, `ProfileSlotSummary`, and `SavedCareerState` with full 50-slot persistence.
     - Docked `<HoverGuideBar>` cleanly beneath a `[transform:translateZ(0)]` flex-1 console shell (automatically hidden during live full-pitch play and boot splash, and visible across Main Menu, all 16 Modes, and Modals), added the **`💡 Hover Menu Guide Bar: ON / OFF`** toggle (`data-guide="settings_hover_guide"`) in `⚙️ Settings`, and wired initial Step-1 `data-guide` attributes onto Zone 2 (`PLAY`, `Prep`, `⇄`, `🎲`), Main Menu page arrows (`◀` / `▶`), and Single-Mode `🏠 Menu`.
- **Engineering Techniques Introduced / Refined:**
  - Single-container DOM event delegation (`closest('[data-guide], [data-guide-text]')`) with equality-guarded state updates and `[transform:translateZ(0)]` fixed-modal containment keeping `<HoverGuideBar>` docked and zero-scrollbar safe across all menu modals.

### `v1.18.0-step2 — 2026-12-06` *(Bottom Hover Menu Guide System — Full Outcome Coverage for Team Draft, Zone 1/2, Utility Drawer, Pager & All 16 Mode Cards)*
- **Modified Files:** `hoverGuideData.ts`, `TeamDraftModal.tsx`, `TopUtilityDrawer.tsx`, `i18nUiStrings.tsx`, `uiComponents.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Expanded Outcome-First Registry (`hoverGuideData.ts`):**
     - Expanded `HOVER_GUIDE_REGISTRY` with clear, outcome-first descriptions covering the entire Team Draft modal (`team_draft_*`), Zone 1 Slim System Header (`zone1_prestige`, `zone1_credits`, `zone1_advisor`, `zone1_audio`, `zone1_lang`, `zone1_help`, `zone1_settings`), Single-Mode Navigator (`nav_prev_mode`, `nav_next_mode`, `nav_mode_select`), Zone 2 Hero Matchup Banner (`zone2_pick_home`, `zone2_pick_away`, `zone2_prev_home`, `zone2_next_home`, `zone2_prev_away`, `zone2_next_away`, `zone2_vs_draft`, `zone2_quick_sim`), Top Utility Drawer (`drawer_*`), Dashboard Pager dots (`dashboard_page_dot_0..3`), and all 16 Mode Cards (`mode_card_SQUAD` through `mode_card_PASSPORT`, plus `mode_card_COACH` and `mode_card_STATS`).
  2. **Team Draft Modal Coverage (`TeamDraftModal.tsx`):**
     - Wired `data-guide` and dynamic `data-guide-tag` / `data-guide-text` attributes across Cup Fixture / Free Exhibition toggles, Home & Away target preview cards, Draft Target toggle, Randomize, Swap Sides, Skip Draft, all 4 filter tabs (`All 398`, `Nations`, `Clubs`, `Top-Rated 82+`), Search input & Clear button, Prev/Next pagination controls, every paginated team card (dynamically explaining Home vs. Away assignment), and Quick Kickoff / Enter Hub CTAs—driven cleanly by `App.tsx`'s single docked `<HoverGuideBar>` with zero double-bar stacking.
  3. **Zone 1, Top Utility Drawer, Language Picker & Zone 2 (`uiComponents.tsx`, `TopUtilityDrawer.tsx`, `i18nUiStrings.tsx`, `App.tsx`):**
     - Wired `zone1_credits`, `zone1_prestige`, and `zone1_advisor` in `GameLogoAnimationHeader`, defaulted `guideKey = 'zone1_lang'` on `<InstantLanguageSelect>`, wired `nav_open_drawer` / `drawer_close` and all popover menu items (`drawer_team_draft`, `drawer_profiles`, `drawer_peek_pitch`, `drawer_settings`, `drawer_fullscreen`, `drawer_help`) in `TopUtilityDrawer.tsx`, and wired all Zone 2 Home/Away arrows, team pills, `VS` draft trigger, and Pre-Match Prep's `Instant Sim` & `Kick Off` buttons.
  4. **Paginated `2×2` Dashboard & Single-Mode Top Bar (`App.tsx`):**
     - Wired all 16 Mode Cards (`mode_card_*`), all 4 page dot indicators (`dashboard_page_dot_0..3`), dynamic cross-page `★ Recommended` jump pill descriptions, and every Single-Mode Top Navigation Bar control (`nav_home`, `nav_prev_mode`, `nav_mode_select`, `nav_next_mode`, `zone1_advisor`, `zone1_lang`, `nav_play`, and `TopUtilityDrawer`).
- **Engineering Techniques Introduced / Refined:**
  - Single-docked modal-bubbling hover/focus delegation (`App.tsx` `[transform:translateZ(0)]` modal containment + `currentScreenKey === 'TEAM_DRAFT'`) eliminating duplicate guide bars while preserving zero-scrollbar layouts, `>= 48×48px` mobile touch targets, and live 22-language translation inside `<HoverGuideBar>`.

### `v1.18.0-step3 — 2026-12-06` *(Bottom Hover Menu Guide System — Full Outcome Coverage for Modes 01–04: Squad & XI, Tactics, Training & Transfers)*
- **Modified Files:** `hoverGuideData.ts`, `App.tsx`, `uiComponents.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Expanded Modes 01–04 Registry (`hoverGuideData.ts`):**
     - Added complete outcome-first `HOVER_GUIDE_REGISTRY` entries for **01. Squad & XI** (`squad_auto_best`, `squad_physio_recovery`, `squad_prev_page`, `squad_next_page`, `squad_filter_xi`, `squad_filter_bench`, `squad_filter_reserves`, `squad_prev_deck`, `squad_next_deck`, `squad_deck_select`, `squad_kit_home`, `squad_kit_away`, `squad_auto_synergy`, `squad_open_playstyles`, `squad_playstyle_scope`, `squad_prev_playstyle`, `squad_next_playstyle`, `squad_gear_shirt`, `squad_gear_boots`, `squad_gear_accessory`, `squad_prev_gear`, `squad_next_gear`, `squad_sleeve_toggle`, `squad_equip_gear_xi`, `squad_open_armory`, `squad_upgrade_whole`, `squad_mobile_stage`, `squad_mobile_synergy`, `squad_mobile_tactics`), **02. Tactics** (`tactics_prev_item`, `tactics_next_item`, `tactics_section_select`, `tactics_prev_formation`, `tactics_next_formation`, `tactics_prev_philosophy`, `tactics_next_philosophy`, `tactics_auto_counter`, `tactics_pair_philosophy`, `tactics_mentality`, `tactics_pressing`, `tactics_tempo`, `tactics_passing`, `tactics_prev_slider`, `tactics_next_slider`, `tactics_coach_mastery`, `tactics_auto_specialists`, `tactics_prev_specialist`, `tactics_next_specialist`, `tactics_specialist_fk`, `tactics_specialist_pen`, `tactics_specialist_lcorner`, `tactics_specialist_rcorner`, `tactics_specialist_captain`), **03. Training** (`training_auto_execute`, `training_auto_best_loadout`, `training_equip_drill`, `training_run_session`, `training_prev_drill`, `training_next_drill`, `training_filter_category`, `training_switch_deck`, `training_practice_rep`), and **04. Transfers** (`transfers_prev_page`, `transfers_next_page`, `transfers_filter_stars`, `transfers_filter_youth`, `transfers_filter_position`, `transfers_filter_tier`, `transfers_filter_region`, `transfers_scout_refresh`, `transfers_reset_filters`).
  2. **01. Squad & XI + 50 PlayStyle Catalog Coverage (`uiComponents.tsx`):**
     - Wired `data-guide` and context-aware `data-guide-tag` / `data-guide-text` attributes across `PlayerPositionStickmanCanvas` (mobile Stage/Synergy/Tactics tabs, S1–S3 PlayStyle slot buttons, live Formation & Tactical System switchers), `StartingXiPlayerSpotlightCarousel` (Prev/Next player, XI/Subs/Reserves tabs, swap-aware player `<select>`, Credits pill, Prev/Select/Next deck switcher, and all 6 Sub-Decks covering Swaps, Auto-Fit, Home/Away kits, dynamic Physio/Recovery, PlayStyles, dynamic Armory Gear unlock/equip/shortfall, Whole-Squad & GK/DEF/MID/FWD unit camps, and all 5 Set-Piece Specialists on mobile & desktop), and `PlayStyle50CatalogModal` (Close, Credits, ALL/GK/DEF/MID/FWD filters, trait selector, Prev/Next, and dynamic Equip S1–S3 buttons).
  3. **02. Tactics, 03. Training & 04. Transfers Coverage (`App.tsx`, `uiComponents.tsx`):**
     - **02. Tactics:** Wired Prev/Next item, Section selector, dynamic Formation / Tactical System / Match Ball / Coach Couture selectors, Auto-Counter, Full Matchup Readiness, Pair With Tactical System, dynamic Line Height / Pressing / Pass Directness / Match Tempo sliders, dynamic Coach Mastery upgrade/shortfall copy, and all 5 Set-Piece Specialist roles on mobile & desktop.
     - **03. Training:** Wired Auto-Execute Match Drills (both in Mode 03 and Settings bottom bar), Auto-Best Loadout, all 3 Match Loadout slot buttons (showing active drill + Mastery Lv.), Live Pitch Drill vs. Passive Prep badges & drill selectors (passing `drillMastery` into `StickmanTrainingGroundPanel`), dynamic Equip Match Drill, Practice Rep, Run Session, Deck Switcher, and Whole-Squad / Unit Camps.
     - **04. Transfers:** Wired Prev/Next target, Global Stars / Youth Academy tabs, Position / Tier / Scouting Camp filters, dynamic Scout Target jump selector, dynamic Free vs. 150 CR Scout/Refresh button, Reset Filters, and dynamic Sign/Promote CTA showing already-on-roster status, exact CR cost when affordable, or exact CR deficit when short.
- **Engineering Techniques Introduced / Refined:**
  - Context-sensitive `data-guide-tag` + `data-guide-text` affordability, mastery, and live-vs-passive drill preview bindings bubbling cleanly into `App.tsx`'s single docked `<HoverGuideBar>` with zero layout shift, zero scrollbars (`overflow-hidden touch-none`), and preserved `>= 48×48px` mobile touch targets.

### `v1.18.0-step3b — 20% Starting Menu BGM Default & Comprehensive Hover Menu Guide Coverage (Modes 05–16 & Modals)` *(2026-12-06)*
- **Modified Files:** `utils/helper.tsx`, `constants.ts`, `playground_config.json`, `App.tsx`, `uiComponents.tsx`, `hoverGuideData.ts`, `UIWidgets.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Synchronized `20%` (`0.20`) Starting Menu BGM Default (`utils/helper.tsx`, `constants.ts`, `playground_config.json`, `App.tsx`, `uiComponents.tsx`):**
     - Standardized initial BGM audio engine gain (`GameAudio.bgmUserVolume` / `bgmTargetVolume`), `CONFIG.defaultMusicVolume`, `playground_config.json`, `App.tsx` React `bgmVolume` state / `AUDIO_PREFS_KEY` fallback / legacy profile slot fallback (`?? 0.20`), unmute restore, and `StadiumMusicLibraryModal` / `ConsoleSettingsModal` slider defaults cleanly to **`0.20` (`20%`)** so menu BGM launches at a comfortable `20%` volume while remaining freely adjustable across `0%–100%`.
  2. **Comprehensive Hover Menu Guide Coverage Across Modes 05–16 & Modals (`hoverGuideData.ts`, `UIWidgets.tsx`, `uiComponents.tsx`, `App.tsx`):**
     - Completed outcome-first `data-guide` and dynamic `data-guide-tag` / `data-guide-text` coverage across Modes `05–16` (*Stadium*, *Locker Room & Armory*, *Celebrations*, *Jukebox*, *Tournaments*, *Social & Viral*, *Mascot Sanctuary*, *Become a Legend*, *Sponsors & Board*, *World Atlas*, *Trophy Vault*, and *Career Passport*) as well as *Settings*, *Pre-Match Readiness*, *Post-Match Report*, *Pause Menu*, *Club Advisor*, *How to Play*, *Goal Replay*, *Language Selector*, and *Select Team & Cup* modals.
- **Engineering Techniques Introduced / Refined:**
  - Single-source `0.20` BGM volume initialization synchronized across Web Audio `GainNode`, HTML5 `<audio>` fallback, React slider state, and per-profile save hydration without overriding user-saved custom slider positions.

### `v1.18.0 (Complete) — 2026-12-06` *(Live Match, Pre-Match, Halftime, Post-Match & Modal Hover Menu Guide Coverage + Final Polish)*
- **Modified Files:** `hoverGuideData.ts`, `App.tsx`, `TopUtilityDrawer.tsx`, `PitchCanvas.tsx`, `uiComponents.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Always-Available Hover Guide Bar Across Live Match, Set Pieces, VAR, Halftime, Post-Match & Modals (`App.tsx`, `PitchCanvas.tsx`, `hoverGuideData.ts`, `uiComponents.tsx`):**
     - Extended `<HoverGuideBar>` coverage to remain docked and active across **Live Match** (`match_pitch_canvas`, `1x/2x/4x` speed, Through Ball `[T]`, Wing Cross `[X]`, Touchline Shouts `[Q/W/E]`, Call for Pass `[C]`, Quick Formation/Mentality/Sub, Heatmap, 5s Goal Replay, Live Match Options Popover, Behind-the-Taker Free Kick/Penalty/Corner controls, VAR Appeal/Calm, and Penalty Shootout), **Pre-Match Readiness** (`prematch_*`, `readiness_*`), **Halftime Dressing Room** (`halftime_talk_*`, `halftime_sub_swap`, `halftime_formation`, `halftime_resume`), **Post-Match Report** (`postmatch_*` including instant Rematch), and **Pause Menu** (`pause_*` + `20%` default BGM & SFX mute controls).
  2. **Modal-Precedence Idle Guide Resolution & Final Consistency Polish (`App.tsx`, `hoverGuideData.ts`, `TopUtilityDrawer.tsx`):**
     - Added dedicated `SCREEN_IDLE_GUIDES` entries for `PAUSE`, `HELP`, `ADVISOR`, `LANGUAGE`, `GOAL_REPLAY`, and `PLAYSTYLES`, and updated `currentScreenKey` stacking precedence in `App.tsx` so opening or closing any modal immediately clears stale hover guides and displays the active modal's idle guide.
     - Wired remaining `data-guide` bindings on `Select Team & Cup` Dossier celebration controls and preview sub-modal Close buttons, added `settings_sfx_mute` and the `20%` BGM preset inside the Pause Menu, and updated `TopUtilityDrawer.tsx`'s Help tooltip to reflect the full **19-Slide Interactive Guide**.
- **Engineering Techniques Introduced / Refined:**
  - Strict modal-precedence `currentScreenKey` state resolver paired with zero-scrollbar `[transform:translateZ(0)]` modal containment ensuring `<HoverGuideBar>` stays cleanly docked, legible, and synchronized across every hub screen, live pitch control, and nested modal.

### `v1.18.0 (Complete) — Bottom Hover Menu Guide System (All 16 Modes, Team Draft, Modals, Live Touchline Controls & 22-Language Reactive Localization)` *(2026-12-06)*
- **Modified Files:** `hoverGuideI18nTags.ts`, `hoverGuideI18nRegistry.ts`, `hoverGuideI18n.ts`, `hoverGuideData.ts`, `HoverGuideBar.tsx`, `App.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Full 22-Language Reactive Hover Guide Localization (`hoverGuideI18n.ts`, `hoverGuideI18nTags.ts`, `hoverGuideI18nRegistry.ts`):**
     - Added `localizeHoverGuide(guide, lang)` and `localizeHoverGuideTag(tag, lang)` supporting all **22 languages** (`en`, `vi`, `es`, `pt`, `fr`, `de`, `it`, `ja`, `ko`, `zh` / `zh-CN`, `ar`, `hi`, `ru`, `tr`, `id`, `th`, `pl`, `nl`, `sv`, `el`, `sw`, `tl` / `fil`) via a 3-tier O(1) memoized localization pipeline:
       - **Tier 1:** Direct 22-language lookup for all **31 `SCREEN_IDLE_GUIDES` (`IDLE_*`)**, all **18 Mode Cards (`mode_card_*`)**, all core Team Draft / Zone 1–2 / Utility Drawer / Live Match / Set-Piece / VAR / Pause / Settings keys, plus a compositional 22-language semantic builder covering every remaining `HOVER_GUIDE_REGISTRY` key across Modes `01–16` and modals.
       - **Tier 2:** Pattern-based 22-language template localizer for dynamic `data-guide-text` strings (Team Draft cards, Recommended jump pill, Tactics formations/systems/sliders/Coach Mastery, Training live/passive drills & loadouts, Transfer previews/signings/CR shortfalls, Squad swaps/gear/camps, and Post-Match Rematch) preserving proper team/player/drill names and numbers intact.
       - **Tier 3:** Fallback through `translateDomString` / `translateGameText` (`i18nUiStrings.tsx` / `i18nData.ts`) with localized action framing so zero raw English leaks on non-English locales.
  2. **Instant Reactive Switching & Arabic RTL Support (`hoverGuideData.ts`, `HoverGuideBar.tsx`, `App.tsx`):**
     - Extended `ResolvedHoverGuide` with optional `key?: string` (`guideKey` for registry entries, `IDLE_${screen}` for idle hints) so `<HoverGuideBar>` localizes reactively via `useMemo(() => localizeHoverGuide(guide, normLang), [guide, normLang])` the instant `langCode` changes—without moving the cursor.
     - Wired `lang={langCode}` into `<HoverGuideBar>` in `App.tsx`, added `data-i18n-skip="true"` to prevent `LiveI18nDOMBridge` double-mutation, and applied `dir={normLang === 'ar' ? 'rtl' : 'ltr'}` on the guide content container while preserving fixed height (`min-h-[46px] sm:min-h-[50px]`), `14px–15px` legible typography, and zero scrollbars.
- **Engineering Techniques Introduced / Refined:**
  - Multi-tier memoized 22-language localization (`GUIDE_CACHE` + O(1) key lookup + regex dynamic template interpolation + RTL content isolation) decoupled from `LiveI18nDOMBridge` via `data-i18n-skip="true"`.

### `v1.19.0 — 2026-12-06` *(Mobile Compatibility, Two-Thumb Touch Controls (`useTouchMode`), 1:1 Canvas Pointer Mapping & Short-Landscape Modal Compaction)*
- **Modified Files:** `TouchControls.tsx`, `App.tsx`, `constants.ts`, `utils/helper.tsx`, `TeamDraftModal.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Dedicated `useTouchMode` Two-Thumb Virtual Touch Controls (`TouchControls.tsx`, `App.tsx`, `constants.ts`):**
     - Added standalone `TouchControls.tsx` (`TouchState`, `createTouchState`, `useTouchMode`, `useTouchReset`, `FloatingStick`, `HoldButton`, `TapButton`, `shapeAxis`, `shapeStick`, `approach`) outside `utils/helper.tsx`, strictly gated on active coarse/touch pointer input (`useTouchMode`) while keeping desktop keyboard/mouse active every frame on all devices.
     - Wired analog `FloatingStick` aiming (`left-8`, clamped base, `bottom: calc(28px + env(safe-area-inset-bottom, 0px))`) and compact right-thumb `TapButton`s (`right-8`, `<= 2` buttons, `min-w-[48px] min-h-[48px]`, guarded `setPointerCapture` + `onLostPointerCapture`) for interactive **Penalty Shootouts** and **Behind-the-Taker Set Pieces** (`DIRECT_FREE_KICK`, `REGULATION_PENALTY`), reading `touchDeadZone`, `touchSteerExpo`, `aimSmoothRate`, and `stickRadiusPx` via `getConfig(...)` from `constants.ts` (`group: 'CONTROLS'`).
     - Added ergonomic `usingTouch` aim/power pacing helpers and a platform-agnostic **`Assist: On / Assist: Off`** opt-in toggle (`useState(false)`) inside the Pause / Game Menu.
  2. **1:1 `<PitchCanvas>` Coordinate Mapping & Mobile HUD Budget (`App.tsx`):**
     - Removed `objectFit: 'contain'` letterboxing on `<PitchCanvas>`, sizing it via `aspectRatio` + `min(100%, calc(100dvh * WIDTH / HEIGHT))` + `h-auto max-w-full max-h-full` so drag/tap aiming coordinates map 1:1 on every screen aspect ratio.
     - Refactored the live-match `<header>` with `w-full max-w-full overflow-x-hidden flex flex-wrap`, `flex-wrap min-w-0` inner clusters, `max-[400px]:hidden` secondary badges, desktop-gated secondary toolbar icons, and an always-visible `shrink-0` `min-w-[48px] min-h-[48px]` Pause Menu button (`0px` horizontal overflow at `360px` portrait and `<= 56px` single-row landscape height).
     - Docked Penalty Shootout and Set-Piece power/spin decks away from bottom touch corners (`0 px²` overlap while `showTouchControls` is true), hid live commentary strips on `max-height: 450px` short-landscape phones, and hid `<HoverGuideBar>` during active mobile/touch match play to keep HUD `< 20%`.
  3. **Short-Landscape (`800×360` / `844×390`) & Portrait (`360×800`) Modal Resilience (`App.tsx`, `utils/helper.tsx`, `TeamDraftModal.tsx`):**
     - Upgraded Pause / Game Menu, `<Overlay>`, `<MenuOverlay>`, and `TeamDraftModal` with decoupled scroll layers, `max-h-[calc(100dvh-16px)] overflow-y-auto touch-auto` cards, `[@media(max-height:450px)]` compaction hiding decorative banners/canvases, and a `<= 4`-row Pause Menu layout where only `Resume` is full-width above a 2-column grid of `min-h-[48px]` actions.
- **Engineering Techniques Introduced / Refined:**
  - Per-control `pointerId` tracking with guarded `setPointerCapture`, `onLostPointerCapture` cleanup, `useTouchReset` lifecycle clearing, and analog `shapeStick` + `approach` exponential smoothing decoupled from React render loops.

### `v1.19.1 — 2026-12-06` *(Balanced 2-Line Typography & Zero-Clip Polish in `HoverGuideBar.tsx`)*
- **Modified Files:** `HoverGuideBar.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **True Balanced 2-Line Wrapping (`HoverGuideBar.tsx`):**
     - Removed `line-clamp-2` (`display: -webkit-box`), which suppressed native CSS `text-wrap: balance` in Chromium, and replaced it with a pure `block w-full` guide `<p>` using `text-balance` + inline `style={{ textWrap: 'balance' } as React.CSSProperties}` so multi-line guide hints split evenly across Line 1 and Line 2.
  2. **Zero Bottom Descender Clipping & Vertical Centering (`HoverGuideBar.tsx`):**
     - Upgraded the docked guide bar height to `min-h-[54px] sm:min-h-[58px] py-2` (removing the tight `max-h-[58px]` clip), paired with `text-[13px] sm:text-[14px] md:text-[14.5px] leading-[1.32] font-medium max-h-[2.85em] overflow-hidden pb-[1px]` and `flex items-center` vertical centering while preserving Arabic RTL (`dir`) and the right-aligned `@2026. Developed by MrLuke1618.` credit.
- **Engineering Techniques Introduced / Refined:**
  - Native CSS `text-wrap: balance` on a pure block container wrapped inside a flex-centered slot (`flex-1 min-w-0 flex items-center`), preventing `-webkit-box` balance suppression and descender clipping with zero layout shift across flex-contained modals.

### `v1.19.2 — 2026-12-06` *(Expanded Dual Live Team Previews & Compact 2x4 Selection Grid in TeamDraftModal)*
- **Modified Files:** `TeamDraftModal.tsx`, `README_ANTIGRAVITY.md`, `assets/README_ANTIGRAVITY.md`, `public/assets/README_ANTIGRAVITY.md`.
- **New & Updated Features / Balance Changes:**
  1. **Full-Height Modal Rebalancing (`TeamDraftModal.tsx`):**
     - Expanded the `TeamDraftModal` dialog card to fill generous usable vertical space above `<HoverGuideBar>` (`max-w-6xl w-full h-full max-h-[98%]`) with zero scrollbars on desktop (`1280×720`, `1440×900`, `1920×1080`) while preserving short-landscape (`[@media(max-height:450px)]`) compaction and touch ergonomics.
  2. **Hero-Sized Dual Live Stadium Previews (`TeamDraftPreviewCanvas` in `TeamDraftModal.tsx`):**
     - Flipped vertical flex ownership so the 2-column `YOUR TEAM` vs `OPPONENT` preview row takes **`flex-1 min-h-[155px] sm:min-h-[185px] lg:min-h-[215px]`**, turning both live animated stadium canvases into the visual centerpiece (2.5×–3×+ taller than before).
     - Added a dedicated full-bleed DPR-scaled `<TeamDraftPreviewCanvas>` rendering curved night-stadium stands with animated cheering crowd dots and flashbulbs, sweeping floodlight beams, club crest backdrop, mowed striped pitch turf with glowing LED horizon ribbon, waving multi-slice national flag mast, couture head coach, star captain stickman with bouncing spinning match ball, cheering non-humanoid club mascot, and a crisp top `ATT • MID • DEF • Formation` broadcast pill—with Home and Away facing each other symmetrically.
  3. **Sleek Compact 2×4 Team Selection Grid (`TeamDraftModal.tsx`):**
     - Converted the paginated team selector grid below `"All (398)"` to `shrink-0` with sleek compact cards (`grid-cols-2 sm:grid-cols-4 gap-1.5`, `min-h-[48px] p-1.5 sm:px-2.5 sm:py-1`) occupying only `~112px–122px` for both rows while keeping every flag, country code, OVR pill, team name, city/confederation sublabel, and `data-guide` hover hint crisp and uncut.
- **Engineering Techniques Introduced / Refined:**
  - Responsive `useLivePreviewSize` + `prepareCanvas` full-bleed DPR scaling (`s = clamp(Math.min(liveW / 320, liveH / 165), 0.65, 1.85)`) eliminating fixed-aspect letterboxing inside tall dual hero showcase cards.











