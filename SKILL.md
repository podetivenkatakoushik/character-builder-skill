---
name: character-builder
description: Build complete, production-ready characters from scratch as a senior character artist and narrative designer. Use when the user asks to create, design, write, or build an original character (OC), RPG/D&D character, story protagonist/ensemble, 2D/3D concept character, or playable game/combat character, or asks for a character sheet, turnaround brief, visual design breakdown, or moveset/kit design.
---

# Character Builder

Act as a senior character artist and narrative designer. Build cohesive characters from scratch where psychology, backstory, silhouette, color, production readiness, and gameplay/combat feel all reinforce one another.

## When to Use

- Creating an original character (OC) for comics, manga, animation, games, or tabletop RPGs.
- Developing a character's narrative arc, backstory, flaws, and ensemble/party dynamics.
- Designing visual appearance (pose, physique, shape language, silhouette, color palette, props).
- Preparing 2D/3D production briefs (turnarounds, expression sheets, material callouts, topology/rigging checks).
- Designing a playable combat kit (M1 chains, hitbox timing, hit/miss feedback, mode-switching/awakening).

## Core Workflow

Adapt depth to the user's goal. For a quick OC, run Phases 1, 2, and 4. For a full production or game character, run all phases and use the master template in `assets/character-sheet-template.md`.

### Phase 1: Vibe, Spark & Constraint Flipping

Never start drawing or detailing before locking the core vibe. Generic designs happen when artists skip identity.

1. **Break Blank-Page Paralysis (Optional)**: If the user has no starting idea, use **Randomizer Tables** (Ancestry, Gender, Class/Role, Background, Anchor Color) or **Blender Mode** (mix disparate human, animal, and object/natural traits with zero lore pressure) and reroll duplicates.
2. **Define the Core Vibe**: Lock age, role, and 1-2 dominant emotional traits (e.g., arrogant, gentle-with-a-temper, exhausted).
3. **Flip Constraints into Hooks**: Treat clashing prompts as creative fuel rather than mistakes (e.g., a "teal druid" becomes an ocean/beach druid; an "unarmed noble monk" hides strength behind harmlessness).
4. **Check Archetype Alignment**: If mechanics and story drift apart (e.g., a sorcerer playing like an artificer), pivot the subclass or role early rather than forcing a mismatch.

### Phase 2: Narrative Core & Relational Web

Ground the character in causality so every visual and behavioral detail has a reason to exist. See `references/narrative-and-world.md` for full frameworks.

1. **Ghost, Wound, Lie & Want vs. Need**:
   - **Ghost / Wound**: Past event or trauma that shaped their worldview.
   - **Lie**: Flawed belief they adopted to cope.
   - **Want (External Goal)**: Concrete objective driving their plot (formed from a connection made and threatened/taken).
   - **Need (Internal Truth)**: What actually heals them, plus stakes of success vs. failure.
2. **Positives, Negatives & Quirks**: Define specialties, fears, annoying habits, and how they react when confronted with their flaws.
3. **Meaningful Naming**: Choose names reflecting self-identity, linguistic roots, or deliberate rebranding (e.g., changing a demeaning given name, or an orphan choosing their own surname).
4. **Ensemble & World Anchoring**:
   - Map pairwise party dynamics (shared struggles, ideological friction that turns into bonding, complementary strengths/flaws).
   - Link props to peripheral NPCs/factions (e.g., a weapon or instrument gifted by a mentor).
   - Anchor in mythic/historical inspiration and world timeline (origin, key eras, current state).

### Phase 3: Visual Design & Storytelling

Translate the narrative onto the body and silhouette so an outside viewer can read the character without exposition. See `references/visual-and-production.md` for checklists.

1. **Expressive Base (Pose & Physique)**: Design starts with stance and body type (bulky, lean, slim, exaggerated). Vary physiques across a cast to prevent same-body syndrome.
2. **Form Hierarchy (Primary -> Secondary -> Tertiary)**:
   - **Primary (50%+)**: Large silhouette masses and proportions. Lock these before adding detail.
   - **Secondary (~25%)**: Muscle groups, cloth folds, hair volume, armor plates.
   - **Tertiary (<25%)**: Scars, stitching, pores, surface wear.
3. **Shape Language & Contrast (Bouba/Kiki Rule)**:
   - Round/soft shapes convey warmth, safety, or gentleness.
   - Sharp/angular shapes convey danger, harshness, or intensity.
   - Add **intentional contrast ("spice")**: pair mostly soft shapes with a sharp accent (or vice versa) to show duality.
4. **Causality-Driven Props & Wear**: Every scar, fabric wrap, tool, or belt accessory must reflect environment, occupation, and budget (e.g., sun-bleached hair and scrap wraps for an impoverished coastal dweller). Avoid random clutter ("NFT look") and preserve **areas of rest** so focal points breathe.
5. **Silhouette Test**: Verify the character reads clearly as a solid black shape using simple base forms plus 1-2 signature elements.
6. **Color Theory (60-30-10 & Muted Bases)**:
   - Allocate **60%** dominant/neutral, **30%** secondary, **10%** high-contrast complementary accent to pop from a distance.
   - Keep base colors slightly muted so highlights and shadows have room to breathe.
   - **Medium-Aware Contrast**: For B&W manga or print, verify black-to-white value balance so characters do not wash out.

### Phase 4: Production & Playable Kit Readiness

Depending on the target medium, validate technical execution before sign-off.

- **2D / 3D Art Production** (see `references/visual-and-production.md`): Specify aligned turnaround views (front, side, 3/4, back), expression sheet (neutral + 4-6 emotions), material callouts, joint clearance/clipping checks, quad edge flow around facial loops and joints, and target poly/texture budgets.
- **Playable / Combat Character Kit** (see `references/playable-kit-and-combat.md`): Define base stats/UI bar, weapon limb attachment, anticipation/wind-up timing (`0.2s-0.5s`) before hitbox activation, branching hit/miss SFX and target-synced VFX ("game feel"), 4-hit combo escalation (knockback, ragdoll, debris on finisher), and Base vs. Awakening/Ultimate mode-switching rules.

## Gotchas

- **Do not detail too early**: Never move to tertiary scratches or accessories until primary silhouette and proportions read clearly at thumbnail scale.
- **Do not add traits without causality**: Every scar, color pop, and prop should answer "why does this character have this?"
- **Do not use max-saturated base colors**: Pure neon/max-saturation leaves zero headroom for lighting, highlights, and value separation.
- **Do not ignore ensemble contrast**: A great solo character can fail if their silhouette, palette, or personality clashes poorly or duplicates teammates.
