# ⚔️ SLASHWORLD — Decision Tree & Decision History
## v1.1 — All Ages · Playful & Whimsical · 8 Maps

---

## PART 1: MASTER DECISION TREE

```
START
│
├── [ONBOARDING]
│   ├── Enter player name → printed on nametag in corner of HUD
│   ├── Choose graphic mode → FILM / NEON / INK / PASTEL / RAINBOW
│   └── Choose game mode → STORY / ARCADE / ZEN / CO-OP
│
├── [STORY MODE — 8 MAPS]
│   │
│   ├── MAP 01: THE OVERGROWN GARDEN (always first)
│   │   ├── Slash positive → score + Karma Multiplier builds
│   │   ├── Slash negative → score penalty + Ecosystem Score drops
│   │   ├── SECRET: Spare hidden frog → 🐸 FROG COMPANION
│   │   └── COMPLETE: Score ≥ 400 → Map 02 unlocks
│   │
│   ├── MAP 02: THE ALIEN INVASION
│   │   ├── Slash alien targets → Alien Containment meter fills
│   │   ├── Slash negative → score penalty + Ecosystem Score drops
│   │   ├── SECRET: Don't slash crystallized bird → thaws next round
│   │   │   ├── Spare → 🐦 BIRD FRIEND COMPANION + gem drops
│   │   │   └── Slash → −90 pts, companion never appears
│   │   ├── SECRET: Alien Gardener spotted → don't slash → ALIEN FRIEND wave
│   │   └── COMPLETE: Alien Containment ≥ 70% → Map 03 unlocks
│   │       └── Containment < 70% → Map 01 visually affected (alien vines creep in)
│   │
│   ├── MAP 03: THE NEON MARKET
│   │   ├── Slash market goods → score + combos
│   │   ├── Slash negative → score penalty + NPC reactions
│   │   │   └── Slash koi → vendor NPC frowns in all future market visits
│   │   ├── SECRET: Spare stray dog → 🐕 DOG COMPANION
│   │   └── COMPLETE: Cumulative score ≥ 1,500 → Map 04 unlocks
│   │
│   ├── MAP 04: THE FROZEN TUNDRA
│   │   ├── Slash synthetic targets → score + Cold Chain combos
│   │   ├── Slash negative → Ecosystem Score critical warnings
│   │   │   └── Slash mammoth → IRREPLACEABLE flag + narrative note
│   │   ├── SECRET: Help lost penguin (gentle push, not slash) → 🐧 PENGUIN COMPANION
│   │   ├── ECOSYSTEM CHECK (end of round)
│   │   │   ├── ≥ 70% → Full colour retained
│   │   │   ├── 40–69% → Map desaturates subtly
│   │   │   └── < 40% → Map goes muted, ambient sound dampens
│   │   └── COMPLETE: Score ≥ 2,500 cumulative → Map 05 unlocks
│   │       └── Ecosystem Score ≥ 70% across Maps 1–4 → Map 05 unlocked as VIVID
│   │           └── Ecosystem Score < 70% → Map 05 unlocks as GREY (visual penalty)
│   │
│   ├── MAP 05: THE GHOST CITY ★ Conditional unlock
│   │   ├── Slash spectral targets → score + memory orbs
│   │   ├── Slash negative → heavy penalties + narrative consequences
│   │   │   └── Slash frozen child echo → −200 pts + screen dims for 5 seconds
│   │   ├── SECRET: Watch ghost child (don't slash) → 👻 GHOST CHILD COMPANION
│   │   ├── MEMORY ORB TRACKING
│   │   │   ├── Orbs collected: 0–4 → story fragments begin
│   │   │   ├── Orbs collected: 5–9 → story builds significantly
│   │   │   └── Orbs collected: 10 → story ending available (after Map 08)
│   │   └── COMPLETE: Ghost Surgeon bonus possible → Map 06 unlocks
│   │
│   ├── MAP 06: THE SPACE JUNKYARD ★ Unlockable
│   │   ├── Slash space debris → score + zero-g combos
│   │   ├── Slash negative → penalties + narrative consequence flags
│   │   │   └── Slash space otters → community outcry (in-game news ticker: "LOCAL BLADE HARMS SPACE OTTERS")
│   │   ├── SECRET: Spare space otter habitat → 🦦 SPACE OTTER COMPANION (×1.1 multiplier)
│   │   ├── SECRET: Find golden record → don't slash → +500 "Leave It For The Stars"
│   │   └── COMPLETE: Score ≥ 3,500 cumulative → Map 07 unlocks
│   │
│   ├── MAP 07: THE VOLCANO ISLAND ★ Unlockable
│   │   ├── Slash lava hazards → score + heat combos
│   │   ├── Slash negative → big penalties
│   │   │   └── Slash obsidian flower → "She bloomed for 10 years. For you." narrator voice
│   │   ├── SECRET: Let lava turtle pass → 🐢 LAVA TURTLE COMPANION (absorbs 1 penalty/round)
│   │   └── COMPLETE: Score ≥ 5,000 cumulative → Map 08 unlocks
│   │       └── Ecosystem Score ≥ 75% throughout → Map 08 unlocks as ENCHANTED (full bloom)
│   │           └── Ecosystem Score < 75% → Map 08 unlocks as WILTED (reduced bonuses)
│   │
│   └── MAP 08: THE ENCHANTED FOREST ★ Final Unlockable
│       ├── Slash dead/corrupted growth → score + forest bonuses
│       ├── Slash negative → largest penalties in game
│       │   ├── Slash tree with face → "It made eye contact." + screen darkens 10 sec
│       │   └── Slash fairy circle → −200 pts + ALL companions look sad for 1 round
│       ├── SECRET: Watch sleeping forest spirit → 🌟 FOREST SPIRIT COMPANION (doubles secrets)
│       ├── FINAL MECHANIC: Clear all dark fungus → forest fully blooms
│       │   └── Bloom triggers permanent visual upgrade to ALL 8 maps 🌸
│       │
│       └── NARRATIVE ENDINGS (triggered after Map 08 complete)
│           │
│           ├── ENDING A: "THE BLADE REMEMBERS" 🌟
│           │   Condition: 10 memory orbs + Ecosystem Score ≥ 80% + ≥ 6 companions
│           │   The Blade is revealed: a gardener who wandered into every world looking for home.
│           │   Every world sends them off. All 8 maps light up simultaneously.
│           │
│           ├── ENDING B: "THE BLADE WONDERS" 🌙
│           │   Condition: 10 memory orbs + Ecosystem Score 50–79% OR fewer than 6 companions
│           │   The Blade has fragments but not the whole picture. The world is still
│           │   beautiful. Some questions stay open. That's okay.
│           │
│           └── ENDING C: "THE WORLD GOES ON" 🍃
│               Condition: Fewer than 10 orbs OR Ecosystem Score < 50%
│               The Blade walks away. The worlds continue without them.
│               A quiet message: "The garden is still growing. So are you."
│
├── POST-GAME UNLOCKS
│   ├── All 3 endings collected → "MASTER BLADE" title + Gold UI skin
│   ├── Ending A only → Ghost City Night Mode + Enchanted Forest Midnight Mode
│   ├── All 8 companions collected → "GENTLE BLADE" badge (rarest achievement)
│   └── Full Ecosystem Score ≥ 85% across all maps → "WORLD KEEPER" badge
│
└── [TOOL SHOP — accessible between all rounds]
    ├── STARTER (Free): Kitchen Knife, Machete, Garden Shears
    ├── MID-TIER (500–900 pts): Katana, Laser Cutter, Dual Blades, Magic Wand-Blade
    └── PREMIUM (2,000–5,000 pts): Light Saber Amber, Light Saber Magenta,
            Plasma Whip, Rainbow Blade, Sonic Blade, Fern Cutter
```

---

## PART 2: DECISION HISTORY LOG

### DH-001 | Target Audience: All Ages ✅ LOCKED
**Previous assumption:** Adults (18+)
**Updated to:** All ages

**Rationale:** All-ages changes the game meaningfully and positively:
- Negative-slash consequences stay emotionally resonant but never frightening (a warm "oof" not a screech)
- Narrative fragments written at a level a child finds poetic, an adult finds layered
- Companion system becomes central (not optional) — kids love companions
- RAINBOW graphic mode added as a fifth option
- Magic Wand-Blade added to mid-tier tools
- Zen Mode framing emphasised for younger/neurodiverse players
- Score feedback uses encouraging language ("That was someone's home!") not shame

**Impact:** Art direction, audio tuning, narrative voice, companion prominence, UI language.

---

### DH-002 | Tone: Playful & Whimsical ✅ LOCKED
**Previous assumption:** Cinematic & stylized (more melancholic)

**Updated to:** Playful & whimsical — Studio Ghibli warmth carrying Chungking Express colour palette

**Rationale:** This is the single biggest tonal update in v1.1. The Chungking Express visual DNA stays — the amber, the grain, the neon — but the *feeling* shifts from wistful adult melancholy to warm curious wonder. Every map now has a personality joke in its tagline. Negative slash consequences use gentle humour ("SPACE OTTERS. Are you serious right now."). Companions have emoji and personality. The narrator is curious and kind, not lonely.

Key changes made:
- All map taglines rewritten in a wry, warm voice
- Fun Facts added to every slash target (shown on-screen flash)
- Companion system elevated to central feature with personality descriptions
- Narrative fragments reframed as curiosity, not grief
- Endings renamed to hopeful/wondering/gentle (not ominous)
- "The Blade" backstory: a gardener who wandered, not a troubled amnesiac

**Impact:** Everything. Tone is the game's soul.

---

### DH-003 | Map Count: 8 Maps ✅ LOCKED
**Previous assumption:** 5 maps

**Updated to:** 8 maps — Garden, Alien Invasion, Neon Market, Frozen Tundra, Ghost City, Space Junkyard, Volcano Island, Enchanted Forest

**Rationale:** 7+ maps requested. We designed 8 to give:
- A satisfying arc (Maps 1–4: Earth / Maps 5–8: Extraordinary)
- Each map has distinct biome, companion, aesthetic, and moral lesson
- Maps 5–8 are unlockable (progression reward)
- Map 8 (Enchanted Forest) acts as the narrative culmination — its full bloom upgrades ALL other maps visually

New maps added (vs v1.0):
- **Space Junkyard** — zero-gravity, space otters, ecological message about space debris
- **Volcano Island** — tropical chaos, lava creatures, heat-based mechanics
- **Enchanted Forest** — magical realism final act, rarest companion, visual climax

**Impact:** Significant scope increase. Task list updated accordingly. Decision tree extended.

---

### DH-004 | Companion System: Elevated to Core Feature ✅ UPDATED
**Previous version:** Optional, discoverable, emotionally resonant

**Updated:** Now central, clearly communicated, 8 companions (one per map), fully described personalities

**Rationale:** For all-ages play, companions are the emotional anchor. A child who has all 8 companions active is invested. The Lava Turtle absorbing a penalty is mechanical AND adorable. The Frog warning you about negative targets before they appear is both useful AND narrative. Space Otter multiplier being passive means even players who forget it's there benefit.

**Companion design rule:** Every companion is earned by CARE, never purchased. This makes the companion system a direct mirror of the ethical scoring system — the game rewards mercy with companionship.

---

### DH-005 | Narrative Tone: From Melancholy to Wonder ✅ UPDATED
**Previous version:** Internal monologue in the style of CKE — lonely, fragmentary, slightly sad

**Updated:** Curious, warm, observational — still fragmentary (the structure stays), but the voice is someone exploring rather than someone processing grief

**Sample rewrite:**
- v1.0: *"I used to think cutting things was simple. Straight lines. Clean edges."*
- v1.1: *"I found a nest in Map 01. I put the knife down. The garden got quieter. It felt like the right thing to do."*

**The Blade's identity:** A gardener who got curious and kept wandering. Their 'amnesia' is not trauma — it's wonder. They've been so absorbed in each new world they forgot to keep track of themselves.

---

### DH-006 | Visual Modes: RAINBOW Added ✅ NEW
**Added:** RAINBOW mode — full saturation, joyful colour burst on every swing

**Rationale:** For all-ages release, a fifth visual mode for pure joyful play was warranted. RAINBOW mode doesn't change gameplay but makes every slash feel celebratory. Companion colours are brighter. Score numbers burst with colour. The game feels like a party.

---

### DH-007 | Fun Facts System ✅ NEW
**Added:** Every slashable target shows a 1-line "Fun Fact" flash on successful slash

**Rationale:** Educational value for younger players + comedy value for older players. "Kessler syndrome averted!" on slashing space debris teaches something. "He was just napping!!" on accidentally slashing the dog is funny and reinforces the lesson. Makes negative slashes memorable rather than just penalising.

---

## PART 3: OPEN DECISIONS (PENDING)

| ID | Decision | Options | Status |
|----|----------|---------|--------|
| DH-008 | Boss encounters per map? | Yes / No / Optional secret wave | OPEN |
| DH-009 | Mobile or console first? | Mobile (swipe) / Console (analog) / Both | OPEN |
| DH-010 | Distinct audio per tool? | Full audio suite / Generic | OPEN |
| DH-011 | Seasonal map variants? | Yes / No / DLC | OPEN |
| DH-012 | The Blade's full origin revealed? | Yes / Ambiguous / Player decides | OPEN |
| DH-013 | Accessibility suite depth? | Full (colorblind, haptic, subtitles) / Basic | OPEN |
| DH-014 | In-app purchases? | None / Cosmetic skins only / New tools | OPEN |
| DH-015 | Can players NAME their companions? | Yes / No | OPEN |
| DH-016 | Competitive multiplayer mode? | Yes (ethical speed-race) / No | OPEN |

---

*SLASHWORLD Decision Tree v1.1 — All Ages · Playful & Whimsical · 8 Maps*
