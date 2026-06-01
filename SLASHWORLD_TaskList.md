# ⚔️ SLASHWORLD — Task List & Development Progress
## Step-by-Step Roadmap from Concept to Launch

---

## OVERVIEW

**Total Phases:** 6
**Estimated Timeline:** 18–24 months (indie team, 4–6 people)
**Current Status:** Phase 0 — Concept Complete ✅

---

## PHASE 0: CONCEPT & STORYBOOK ✅ COMPLETE

> *Define what the game IS before touching code.*

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 0.1 | Write game concept brief | Designer | ✅ Done | Core loop, world, tone defined |
| 0.2 | Define visual style (Chungking Express DNA) | Art Director | ✅ Done | Film grain, neon, amber/magenta palette |
| 0.3 | Define all 5 maps — targets, scores, atmosphere | Designer | ✅ Done | Positive + negative slash tables complete |
| 0.4 | Define tool arsenal (starter → premium) | Designer | ✅ Done | 12 tools across 3 tiers |
| 0.5 | Define scoring philosophy & Ecosystem Score | Game Designer | ✅ Done | Karma Multiplier + Ecosystem degradation |
| 0.6 | Write narrative frame (The Blade / memory orbs) | Writer | ✅ Done | Fragment-based, CKE monologue style |
| 0.7 | Define all game modes (Story/Arcade/Zen/Co-op) | Designer | ✅ Done | |
| 0.8 | Build Decision Tree (branching + unlock logic) | Designer | ✅ Done | See DecisionTree document |
| 0.9 | Log all open design decisions (DH-009 to DH-016) | Designer | ✅ Done | 8 decisions pending answers |

**Phase 0 Deliverable:** Storybook, Decision Tree, Task List (this document)
**Gate to Phase 1:** Stakeholder/team review of storybook. Answer at least 4 of 8 open decisions.

---

## PHASE 1: PRE-PRODUCTION 🔲 NOT STARTED

> *Resolve open questions. Build the prototype. Establish the pipeline.*

### 1A — Design Lock (Weeks 1–3)

| # | Task | Owner | Status | Depends On |
|---|------|-------|--------|------------|
| 1.1 | Answer Open Decisions DH-009 to DH-016 | Full team | 🔲 Todo | Phase 0 complete |
| 1.2 | Choose primary platform (mobile / console / PC) | Producer | 🔲 Todo | DH-010 |
| 1.3 | Design touch controls (if mobile) OR analog controls (if console) | UX Designer | 🔲 Todo | 1.2 |
| 1.4 | Finalize 3 graphic modes (INK and PASTEL pending full design) | Art Director | 🔲 Todo | |
| 1.5 | Write full voiceover script (all 5 maps × memory fragments) | Writer | 🔲 Todo | DH-013 |
| 1.6 | Define boss encounter design (if DH-009 = Yes) | Level Designer | 🔲 Todo | DH-009 |
| 1.7 | Create full item catalog (every slashable object, all maps) | Designer | 🔲 Todo | |
| 1.8 | Finalize age rating target and adjust content accordingly | Designer + Legal | 🔲 Todo | DH-016 |

### 1B — Technical Architecture (Weeks 2–4)

| # | Task | Owner | Status | Depends On |
|---|------|-------|--------|------------|
| 1.9 | Choose game engine (Unity / Unreal / Godot) | Tech Lead | 🔲 Todo | 1.2 |
| 1.10 | Define physics model for slash detection | Developer | 🔲 Todo | 1.9 |
| 1.11 | Design Ecosystem Score data model | Developer | 🔲 Todo | |
| 1.12 | Design player state persistence (save/load progress) | Developer | 🔲 Todo | |
| 1.13 | Define audio architecture (engine, spatial audio, per-tool sounds) | Audio Engineer | 🔲 Todo | DH-011 |
| 1.14 | Set up CI/CD pipeline and version control | Tech Lead | 🔲 Todo | |
| 1.15 | Define online co-op infrastructure (if DH-015 supports it) | Developer | 🔲 Todo | |

### 1C — Prototype (Weeks 3–6)

| # | Task | Owner | Status | Depends On |
|---|------|-------|--------|------------|
| 1.16 | Build grey-box prototype: Map 01 only | Developer | 🔲 Todo | 1.9, 1.10 |
| 1.17 | Implement basic slash detection + score feedback | Developer | 🔲 Todo | 1.16 |
| 1.18 | Implement positive vs negative slash feedback (flash/sound) | Developer | 🔲 Todo | 1.17 |
| 1.19 | Implement Karma Multiplier chain (×1.5 → ×3) | Developer | 🔲 Todo | 1.17 |
| 1.20 | Prototype first tool: Kitchen Knife (first person hand) | Developer + Artist | 🔲 Todo | |
| 1.21 | Internal playtest #1 — does the slash feel good? | Full team | 🔲 Todo | 1.20 |

**Phase 1 Deliverable:** Playable grey-box prototype of Map 01 with basic scoring
**Gate to Phase 2:** Playtest #1 passes — core slash mechanic is satisfying

---

## PHASE 2: ALPHA — CORE BUILD 🔲 NOT STARTED

> *Build the full game skeleton. All 5 maps functional. All tools present.*

### 2A — Map Production (Months 2–5)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 2.1 | Full art pass: Map 01 — The Overgrown Garden | 3D Artist + Art Director | 🔲 |
| 2.2 | Full art pass: Map 02 — The Alien Invasion | 3D Artist + Art Director | 🔲 |
| 2.3 | Full art pass: Map 03 — The Neon Market | 3D Artist + Art Director | 🔲 |
| 2.4 | Full art pass: Map 04 — The Frozen Tundra | 3D Artist + Art Director | 🔲 |
| 2.5 | Full art pass: Map 05 — The Ghost City | 3D Artist + Art Director | 🔲 |
| 2.6 | Implement all slashable objects with collision + score values | Developer | 🔲 |
| 2.7 | Implement Ecosystem Score per map + visual degradation logic | Developer | 🔲 |
| 2.8 | Implement map unlock logic (score gates + ecosystem gate) | Developer | 🔲 |
| 2.9 | Implement companion system (bird + dog mercy mechanic) | Developer | 🔲 |

### 2B — Tool Production (Months 3–5)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 2.10 | Build all 3 starter tools (Knife, Machete, Shears) — 3D + animation | Artist | 🔲 |
| 2.11 | Build all 3 mid-tier tools (Katana, Laser, Dual Blades) | Artist | 🔲 |
| 2.12 | Build all 4 premium tools (Sabers, Plasma Whip, Sonic Blade) | Artist | 🔲 |
| 2.13 | Implement Tool Shop UI + purchase logic | Developer + UX | 🔲 |
| 2.14 | Implement all tool-specific visual effects (laser beam, saber glow, etc.) | VFX Artist | 🔲 |
| 2.15 | Implement all tool-specific audio (if DH-011 = Yes) | Audio Engineer | 🔲 |

### 2C — Visual Style System (Months 3–4)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 2.16 | Implement FILM mode (grain overlay, motion blur, amber color grade) | VFX / Tech Artist | 🔲 |
| 2.17 | Implement NEON mode (hard edge glow, no grain, saturated) | VFX / Tech Artist | 🔲 |
| 2.18 | Implement INK mode (high contrast B&W + single accent color) | VFX / Tech Artist | 🔲 |
| 2.19 | Implement PASTEL mode (desaturated, soft shadows) | VFX / Tech Artist | 🔲 |
| 2.20 | Allow color style toggle from pause menu at any time | Developer | 🔲 |

### 2D — Game Modes (Months 4–5)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 2.21 | Implement Story Mode (sequential map unlocks + narrative) | Developer | 🔲 |
| 2.22 | Implement Arcade Mode (90-second rounds + leaderboard) | Developer | 🔲 |
| 2.23 | Implement Zen Mode (no timer, no UI, ambient only) | Developer | 🔲 |
| 2.24 | Implement Local Co-op (split screen + shared multiplier logic) | Developer | 🔲 |
| 2.25 | Implement Online Co-op (if infrastructure ready) | Developer | 🔲 |

### 2E — Narrative (Months 4–5)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 2.26 | Record all voiceover (The Blade's memory fragments — all maps) | Voice Actor + Audio | 🔲 |
| 2.27 | Implement memory orb trigger system (slash → voiceover plays) | Developer | 🔲 |
| 2.28 | Implement 3 narrative endings (A/B/C based on orbs + ecosystem) | Developer + Writer | 🔲 |
| 2.29 | Write and implement end-game summary screen | Writer + UX | 🔲 |

**Phase 2 Deliverable:** Full Alpha build — all 5 maps, all tools, all modes playable
**Gate to Phase 3:** Internal playtest #2 — is every map fun? Does the ethical system feel meaningful?

---

## PHASE 3: BETA — POLISH & PLAYTESTING 🔲 NOT STARTED

> *Fix what's broken. Tune what's unbalanced. Make it feel alive.*

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 3.1 | External playtest #1 (20 players) — map clarity feedback | Producer | Target: diverse age range |
| 3.2 | Balance all score values (positive/negative) based on playtest data | Game Designer | |
| 3.3 | Tune Karma Multiplier timing and chain length | Game Designer | |
| 3.4 | Tune Ecosystem Score thresholds (too punishing? too lenient?) | Game Designer | |
| 3.5 | Performance optimization for all 5 maps | Developer | Target: 60fps on all platforms |
| 3.6 | Audio mix — master all ambient tracks, SFX, voiceover levels | Audio Engineer | |
| 3.7 | Implement full accessibility suite (if DH-014 = Yes) | Developer + UX | Colorblind modes, haptic, subtitles |
| 3.8 | External playtest #2 (40 players) — full game run-through | Producer | Focus: pacing, ethics system legibility |
| 3.9 | Fix all critical bugs from Playtest #2 | Developer | |
| 3.10 | Localization (minimum: EN, DE, FR, JP, ZH) | Localization Team | |
| 3.11 | Legal review: music rights, visual references, age rating submission | Legal | |
| 3.12 | Implement in-app economy (if DH-015 = Cosmetic only) | Developer | |

**Phase 3 Deliverable:** Beta build — feature-complete, playtest-validated
**Gate to Phase 4:** Beta build passes age rating. No game-breaking bugs. Score balance confirmed.

---

## PHASE 4: RELEASE CANDIDATE 🔲 NOT STARTED

> *Final QA. Platform certification. Marketing launch.*

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 4.1 | Full QA pass — all maps, all tools, all modes | QA Team | |
| 4.2 | Platform certification submission (App Store / Steam / Console) | Producer | |
| 4.3 | Build press kit (screenshots, trailer, one-sheet) | Marketing | Chungking Express aesthetic throughout |
| 4.4 | Build game trailer (edited in-game footage, music-driven) | Editor + Marketing | |
| 4.5 | Set up leaderboard backend infrastructure | Developer | |
| 4.6 | Soft launch (limited region) — gather real-world performance data | Producer | |
| 4.7 | Patch from soft launch data | Developer | |
| 4.8 | GLOBAL LAUNCH | All | 🎉 |

---

## PHASE 5: POST-LAUNCH 🔲 FUTURE

> *Keep the world alive. Grow the playerbase. Deepen the story.*

| # | Task | Priority | Notes |
|---|------|----------|-------|
| 5.1 | Seasonal Map Variants (Garden in winter, Market in monsoon) | Medium | If DH-012 = Yes |
| 5.2 | Boss Encounter DLC (one per map) | High | If DH-009 = Yes |
| 5.3 | New Tool Tier: Legendary Weapons | Medium | Community vote on designs |
| 5.4 | Expanded narrative: The Blade's origin story | High | If DH-013 = Full reveal |
| 5.5 | Map 06 (TBD) — community-voted theme | Low | Post 6-month milestone |
| 5.6 | Ghost City Night Mode (unlocked for Ending A holders) | Medium | |
| 5.7 | Speed-run mode leaderboard | Low | Community request tracking |
| 5.8 | Achievement / badge system deep expansion | Medium | |

---

## CURRENT PRIORITY QUEUE

> *What to do right now, in order.*

1. ✅ Storybook complete
2. ✅ Decision Tree complete
3. ✅ Task List complete
4. **🔲 NEXT:** Answer Open Decisions DH-009 through DH-016 (see DecisionTree doc)
5. **🔲 NEXT:** Choose game engine and primary platform
6. **🔲 NEXT:** Build grey-box prototype of Map 01
7. **🔲 NEXT:** Internal playtest #1

---

## QUICK REFERENCE: OPEN QUESTIONS TO ANSWER BEFORE PHASE 1

| # | Question | Why It Matters |
|---|----------|---------------|
| DH-009 | Boss encounters per map? | Affects level design scope significantly |
| DH-010 | Mobile or console first? | Determines input design + art resolution |
| DH-011 | Unique audio per tool? | Affects audio budget and production time |
| DH-012 | Seasonal map variants? | Affects art resource planning |
| DH-013 | Does The Blade remember? | Defines the narrative ending |
| DH-014 | Full accessibility suite? | Required for certain platform certifications |
| DH-015 | In-app purchases? | Affects monetization + age rating |
| DH-016 | Target age rating? | Affects content in negative-slash consequences |

---

*SLASHWORLD Task List v1.0 — Living document*
*Updated at end of each phase sprint*
