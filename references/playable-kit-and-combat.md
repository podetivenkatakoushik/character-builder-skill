# Playable Character Kit and Combat Feel Reference

Use this reference during Phase 4 when designing a playable game character, action moveset, or custom engine/Roblox character kit.

## 1. Base Character & Kit Architecture

- **Identity & HUD**: Define character name, base movement/sprint animation style, and resource/ultimate bar color.
- **Kit Layout**:
  - **Passive / Special (R-Key)**: Signature utility or stance move with an explicit cooldown.
  - **Basic Combo (M1)**: 4-hit melee or projectile chain.
  - **Base Skills (1-4)**: Four core abilities with distinct roles (gap-closer, poke/ranged, defensive/counter, combo extender), keybinds, and cooldowns.
  - **Awakening / Ultimate Mode**: Transformation state with dedicated activation VFX/SFX, duration, and startup delay.

## 2. Weapon & Gear Attachment

- **Limb Binding**: Attach weapon meshes and textures to the exact skeletal limb (e.g., right hand, back socket).
- **Transform Tuning**: Verify position, rotation, and scale in both idle and active swing poses to prevent wrist clipping.
- **Persistence**: Set permanent gear duration to infinite (or toggle visibility cleanly during sheathing/transformation states).

## 3. Combat Timing & "Game Feel" (Juice)

Never trigger damage on frame 0 without visual telegraphing, and never leave hits feeling weightless.

- **Anticipation / Wind-Up**: Add a `0.2s-0.5s` wait between animation start and hitbox spawn so the strike visibly connects when the hitbox activates.
- **Hitbox Rules**:
  - Enable target **stun/flinch animation** on hit for immediate readability.
  - Configure **multi-target vs. single-target** intentionally based on the move's role.
- **Melee Trail VFX**: Attach a motion trail to the striking limb or weapon with tuned opacity so swing arcs read clearly.
- **Branching Hit / Miss Feedback**:
  - **Miss / Swing Branch** (flipped hit-cancel): Plays air-whoosh SFX only when the hitbox misses.
  - **Hit Branch** (unflipped hit-cancel): Plays heavy impact SFX + optional spark VFX only when hitting a target.
  - **Target-Synced Branch**: Spawns VFX directly inside the target hitbox area (e.g., brief glowing hit-flash around `0.5` opacity + directional impact particles) so hits feel snappy.

## 4. Combo Escalation & Finisher Design

- **Variety Across Hits**: Duplicate base M1 timing across a 4-hit chain, but vary animations and SFX on hits 1-4 so chains never feel repetitive.
- **End-Lag / Recovery**: Place a `0.3s-0.5s` wait at the end of branches to govern combo cadence and punish windows.
- **4th-Hit Finisher Escalation**:
  - Apply **knockback velocity** (e.g., `30-45` units relative to attacker orientation).
  - Trigger **ragdoll** on the target (using relative orientation; avoid full/uncontrolled ragdoll unless intended for comedy or heavy slams).
  - Add **environmental debris/destruction** in hitbox settings for weight.

## 5. Mode Switching (Base vs. Awakening / Ultimate)

Keep HUDs clean and prevent overlapping kits during transformations:

- **Base Moves**: Enable `Hide in Awakening` so base skills vanish when transformed.
- **Ultimate Moves**: Enable `Hide in Base` so ultimate skills only appear during Awakening.
- **Transformation Beat**: Pair the Awakening trigger with a brief delay, camera/aura VFX, and audio cue before granting access to the Ultimate moveset.
