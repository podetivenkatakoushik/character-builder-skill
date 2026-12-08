# Character Builder Skill

A structured, production-ready AI skill that acts as a **senior character artist and narrative designer** to build complete original characters (OCs) from scratch—connecting psychology, backstory, silhouette, color, 2D/3D production readiness, and playable combat feel into one cohesive pipeline.

## What This Skill Covers

1. **Phase 1: Vibe, Spark & Constraint Flipping**
   - Randomizer starter tables (Ancestry, Gender, Role/Class, Background, Anchor Color) and *Blender Mode* improvisation to break blank-page paralysis.
   - Locking the core emotional vibe before drawing or detailing.
   - Turning clashing constraints into narrative hooks and checking archetype alignment early.

2. **Phase 2: Narrative Core & Relational Web**
   - **Character Arc Engine**: Ghost/Wound, the Lie they believe, inciting connection & loss, Want (external goal) vs. Need (internal truth), and stakes.
   - **Depth & Naming**: Specialties, fears, social friction/annoying habits, and meaningful naming or rebranding.
   - **Ensemble & World Anchoring**: Pairwise party dynamics, prop-to-NPC connections, mythic/historical inspiration, and world timeline placement.

3. **Phase 3: Visual Design & Storytelling**
   - **Expressive Base**: Vibe-first posture, line of action, and varied body types to avoid same-body syndrome.
   - **Form Hierarchy**: Primary (50%+ silhouette/mass) → Secondary (~25% anatomy/cloth/armor) → Tertiary (<25% scars/stitching/wear) with intentional areas of rest.
   - **Shape Language & Contrast**: Bouba/Kiki shape psychology paired with 10–20% contrasting accents.
   - **Color & Medium Awareness**: 60-30-10 color balance, muted base tones for lighting headroom, and grayscale/medium-specific contrast checks.

4. **Phase 4: Production & Playable Kit Readiness**
   - **2D/3D Art Production**: Aligned turnaround briefs, expression sheets, material callouts, quad edge flow, joint clearance/clipping checks, and platform poly/texture budgets.
   - **Playable Combat Kit**: Weapon limb binding, `0.2s–0.5s` wind-up anticipation, branching hit/miss SFX & target-synced hit VFX, 4-hit M1 combo escalation (knockback, ragdoll, debris), and Base vs. Awakening/Ultimate mode switching.

## Repository Structure

```text
character-builder/
├── SKILL.md                              # Core skill instructions and workflow
├── references/
│   ├── narrative-and-world.md            # Randomizer tables, arcs, naming, ensemble dynamics
│   ├── visual-and-production.md          # Shape language, 60-30-10 color, 2D/3D checklists
│   └── playable-kit-and-combat.md        # Combat timing, hit-feedback juice, mode switching
└── assets/
    └── character-sheet-template.md       # Master character sheet template
