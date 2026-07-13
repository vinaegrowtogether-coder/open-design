# Vinae Design System

> Tokens extracted directly from the Vinae Storyboard mockups.
> This is the single source of truth for every visual decision in the app.

---

## 1. Brand

**Vinae** is a silent, gesture-driven plant care companion. No narration, no sound cues, no notifications that shout. The design language is calm, precise, and alive — like tending to a living thing.

**Product domain:** Mobile plant-care app (iOS). Device frame: 390 × 844, 48px corner radius, #0E0E0C bezel. Canvas desk: #EDECE7 behind every phone frame.

---

## 2. Color Tokens

All values pulled directly from the storyboard mockups.

```css
:root {
  /* Primary green — actions, primary buttons, thriving status */
  --bg:      #FBFBF9;
  --surface: #FFFFFF;
  --fg:      #1C1C1E;
  --muted:   #636366;
  --border:  #E5E1D8;
  --accent:  #146C4B;

  /* Terracotta — journal milestones, plant-parent thresholds,
     "Cleared up" pest milestones, warm callouts */
  --accent-warm: #C97B4A;

  /* iOS blue — system sign-in, secondary actions */
  --accent-blue: #0A84FF;

  /* Wordmark mint — Vinae wordmark, subtle highlights */
  --accent-mint: #A8D4B8;

  /* Canvas / desk — background behind phone frames */
  --canvas:    #EDECE7;

  /* Chrome — device bezel */
  --chrome:    #0E0E0C;

  /* Lavender — "What to expect" / forecast / schedule windows */
  --accent-lavender: #B8A9E8;

  /* Amber — "Needs attention" pest signals, warning state */
  --accent-amber:  #D49A2C;

  /* Calm green — pest "Cleared up" relief state */
  --accent-relief: #7AB87A;

  /* Error — red, used sparingly for destructive actions */
  --danger:      #E54D4D;

  /* Glass card base */
  --glass-bg:    rgba(255, 255, 255, 0.68);
}
```

### Color usage rules

| Token | Share of pixels | Where it lives |
|---|---|---|
| `--bg` (#FBFBF9) | 70–85% | App background, safe zone |
| `--surface` (#FFFFFF) | 5–10% | Cards, sheets, modals |
| `--fg` (#1C1C1E) | 5–8% | Headlines, body text |
| `--muted` (#636366) | 3–5% | Secondary text, labels |
| `--border` (#E5E1D8) | 1–2% | Hairlines, dividers |
| `--accent` (#146C4B) | 2–4% | Primary CTA, thriving status |
| `--accent-warm` (#C97B4A) | 1–2% | Journal milestones, plant-parent thresholds |
| `--accent-lavender` (#B8A9E8) | 1% | Forecast / "what to expect" |
| `--accent-amber` (#D49A2C) | 1% | "Needs attention" pest signals |
| `--accent-relief` (#7AB87A) | <1% | Pest "Cleared up" milestone |
| `--accent-mint` (#A8D4B8) | <1% | Wordmark, subtle highlights |
| `--accent-blue` (#0A84FF) | <1% | Sign in with Apple/Google, secondary actions |
| `--danger` (#E54D4D) | <1% | Destructive actions only |

**Hard caps:**
- At most **2 visible uses of `--accent` per screen**.
- Status colors (amber, relief, calm green) never appear together on the same card.
- Lavender is reserved exclusively for "What to expect" / forecast contexts across all five interactions.
- Terracotta is fixed for journal milestones and skill/milestone feed moments.

---

## 3. Typography

### Font families

| Role | Font | Weights |
|---|---|---|
| **Wordmark** | Great Vibes | Regular |
| **Headlines / Plant names / Reveal cards** | DM Serif Display | Regular |
| **Body / Buttons / Labels** | Jost | 300 / 400 / 500 / 600 |
| **Camera/Scan chrome / Technical** | DM Mono | Regular |

### Type scale

| Role | Size | Line height | Weight | Letter-spacing | Where |
|---|---|---|---|---|---|
| Display | 32–40px | 1.1 | 600 | -0.02em | Cover slides, major section headers |
| H1 | 24–28px | 1.15 | 600 | -0.01em | Screen titles, plant names |
| H2 | 20–22px | 1.2 | 500 | 0 | Section headers, card titles |
| H3 | 17–18px | 1.2 | 500 | 0 | Sub-sections, card subtitles |
| Body | 15–16px | 1.5 | 400 | 0 | Body copy, descriptions |
| Small | 13–14px | 1.5 | 300/400 | 0.01em | Footnotes, metadata, chips |
| Caption | 11–12px | 1.4 | 300 | 0.02em | Date/weather footers, status pills |
| Label | 11–12px | 1.4 | 500 | 0.06em | UPPERCASE section labels, chips |

### Typography rules

- **ALL CAPS labels** must have `letter-spacing: 0.06em` minimum.
- **Display text (≥24px)** must have negative tracking (`-0.01em` to `-0.02em`).
- **Small text (≤14px)** must have slight positive tracking (`0.01em`).
- Maximum **2 typefaces visible above the fold** (DM Serif Display + Jost).
- DM Mono appears only in camera/viewfinder chrome and technical placeholders — never in body copy.
- Great Vibes is used for the Vinae wordmark only — never as body or heading text.

---

## 4. Spacing & Layout

### Spacing scale

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
}
```

### Layout rules

- Content area: **390px** width (iPhone standard).
- Horizontal padding: **16px** on screens, **20px** on cards.
- Card corner radius: **12px** (standard cards), **24px** (bottom sheets), **44px** (pill buttons), **48px** (device frame).
- Gap between cards: **12px** (standard), **8px** (dense rows).
- Section spacing: **24px** between major sections.

---

## 5. Components

### Glass Card

```css
.glass-card {
  background: rgba(255, 255, 255, 0.68);
  backdrop-filter: blur(20px) saturate(160%);
  border-radius: 12px;
  border: 1px solid rgba(229, 225, 216, 0.5);
  padding: 16px;
}
```

**Usage:** Annotation cards, reveal cards, journal entries, signal cards, result summaries. The glass treatment is reserved for floating UI layers — never for full-page backgrounds.

### Primary Pill Button

```css
.pill-button {
  border-radius: 44px;
  height: 44px; /* minimum touch target */
  padding: 0 24px;
  font: 500 15px/1.4 Jost, sans-serif;
}

/* Filled */
.pill-button--filled {
  background: #146C4B;
  color: #FFFFFF;
  border: none;
}

/* Outlined */
.pill-button--outlined {
  background: transparent;
  color: #1C1C1E;
  border: 1px solid #E5E1D8;
}
```

**Usage:** Primary CTAs, "Document this moment" (outlined, never filled — it's an invitation), sign-in buttons.

### Status Pill

```css
.status-pill {
  border-radius: 999px;
  padding: 4px 10px;
  font: 500 11px/1.3 Jost, sans-serif;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

/* Thriving */
.status-pill--thriving {
  background: rgba(20, 108, 75, 0.1);
  color: #146C4B;
}

/* Needs attention */
.status-pill--attention {
  background: rgba(212, 154, 44, 0.1);
  color: #D49A2C;
}

/* Flagged */
.status-pill--flagged {
  background: rgba(184, 169, 232, 0.15);
  color: #8B7BD4;
}
```

### Progress Indicator

4-bar foundation progress: step dots (1 of 4) during onboarding. Outlined dots for completed steps, filled for current step.

### Bottom Sheet

```css
.bottom-sheet {
  border-radius: 24px 24px 0 0;
  background: #FFFFFF;
  /* Backdrop */
  position: fixed;
  inset: 0;
  background: rgba(14, 14, 12, 0.4);
}
```

**Usage:** Every Vinae interaction uses this mechanic — check-in prompt, add plant, add room, settings, species correction. Never inline editing, never separate full-screen routes.

### Device Frame

```css
.device-frame {
  width: 390px;
  height: 844px;
  border-radius: 48px;
  border: 8px solid #0E0E0C;
  overflow: hidden;
  background: #FBFBF9;
}
```

### Photo Grid (Result Card)

- Whole plant: large, left column
- Leaves + soil: stacked, right column
- Matches capture order (plant → leaves → soil)
- Light reflection card treatment, not full-screen black

### Timeline / Staggered Cards

Grouped setting cards stagger on load (60ms offset each). Used in Settings, Journal, Tend feed.

---

## 6. Motion System

### Easing curves

```css
/* iOS Spring — overshoot spring, sheet/card pop-ins */
--ios-spring: cubic-bezier(0.32, 1.35, 0.44, 1);

/* iOS Fluid — sheet-up, scrim, directional slides */
--ios-fluid: cubic-bezier(0.32, 0.72, 0, 1);

/* Button press */
--button-press: cubic-bezier(0.25, 1, 0.5, 1);
```

### Motion tokens

| Animation | Duration | Easing | Where |
|---|---|---|---|
| Fade-up entrance | 380ms | `--ios-fluid` | Every screen load |
| Scrim fade (0→1) | 300ms | ease | Sheet backdrop |
| Sheet-up (translateY 100%→0) | 380ms | `--ios-fluid` | Bottom sheets |
| Button press (scale + opacity) | 200ms | `--button-press` | CTA taps |
| Directional push/slide | ~360ms | `--ios-fluid` | Forward navigation |
| Photo step slide | ~220ms | `--ios-fluid` | Check-in photo sequence |
| Flash frame (shutter) | 120ms | ease | Camera capture |
| Needle sweep | ~500ms | ease-out + overshoot | Compass reading |
| Cross-fade (onboarding → app) | 300ms | ease | Transition between surfaces |
| Shared-element morph | — | spring | Room card grows into My Home |
| Checkmark pop (scale 0.4→1.15→1) | 500ms | `--ios-spring` | Confirm actions |
| Ambient drift | 14s | ease-in-out infinite | Idle background elements only |
| Chevron rotate (accordion) | ~200ms | ease | Care Reference expand/collapse |
| Stagger offset | 60ms | — | Grouped setting cards |

### Motion principles

1. **Silent** — no sound cues, no vibration beyond light impact haptic on CTAs.
2. **Gesture-driven** — drag-to-dismiss sheets, swipe navigation.
3. **No hard cuts** — every screen transition is a directional slide or fade. Hard cuts are reserved for camera flash frames only.
4. **Ambient drift is idle-only** — never on interactive content.
5. **One decisive motion per screen** — don't layer fade + slide + scale on the same element.

---

## 7. Interaction Patterns

### Onboarding Flow

6 steps: Welcome → Location → Location confirmed → Room → Camera → Compass → Completion. 4-bar progress indicator on steps 1–4.

### Tend (Home) Dashboard

- Season label ("Late June") always visible.
- Empty state: "Nothing to tend yet" + "Add a plant" CTA.
- Populated: Today (scheduled care), Coming up (future care), Plants (horizontal scroll cards).

### Check-in Flow

6 steps: Prompt → Photo 1 (whole plant) → Photo 2 (leaves) → Photo 3 (soil) → [Conditional: directed request] → Result.

### Five Interactions

Each follows the same 4–6 step structure:
1. **Signal** (Vinae-initiated notice card)
2. **Action** (confirm / go do it)
3. **Confirm** (checkmark pop)
4. **Forecast** (what to expect, lavender)
5. **Journal entry** (terracotta milestone)

The five: Water, Fertilize, Repot, Prune, Pest.

### Journal

- Daily Practice card (always at top, single slot).
- Three tiers: Foundational → Developing → Attuned.
- History feed: photo-first tend entries, check-in cards, text notes.

### Plant Profile (Plant Passport)

- Segmented tabs: Identity / Care / Journal / Schedule.
- Identity: Summary, hero photo, name/species, Location pills, Vitals grid.
- Care: Things Vinae Noticed, About chips, Care Reference (collapsible accordion).
- Skills shelf: binary (filled = earned, outlined = not yet), 8 total.

---

## 8. Surface Grammar

### Card hierarchy

| Priority | Treatment | Use case |
|---|---|---|
| 1 | Full-bleed photo + overlay | Hero screens, welcome cards |
| 2 | White card, hairline border, 12px radius | Standard content cards |
| 3 | Glass card (blur + saturate) | Floating annotations, sheets |
| 4 | Plain text, muted | Secondary info, footnotes |

### Empty / Quiet states

- No fake content. Honest placeholders.
- "Nothing to tend yet" points at the one action that fixes it.
- "Nothing to say yet" italic line, no card, no dashed border.
- Zeros in Vitals grid are real zeros, not "coming soon."

---

## 9. Do / Don't

### Do

- Use `--accent` (#146C4B) for primary actions and thriving states.
- Use terracotta (#C97B4A) for journal milestones and skill moments.
- Use lavender (#B8A9E8) for forecast / "what to expect" only.
- Use amber (#D49A2C) for "Needs attention" pest signals.
- Use calm green (#7AB87A) for pest "Cleared up" relief.
- Keep motion silent and gesture-driven.
- Design for 390px width first.

### Don't

- Use more than 2 accent colors on one screen.
- Use hard cuts for navigation (camera flash frames are the only exception).
- Show fake or placeholder data — use honest empty states.
- Use gradients as decoration.
- Use system fonts as display faces (DM Serif Display is the display).
- Invent components not in this system.
- Use DM Mono outside camera/scan chrome.
- Use Great Vibes outside the wordmark.

---

## 10. File Structure

```
DESIGN.md              ← you are here
tokens/
  colors.md            ← color tokens with OKLch conversions
  typography.md        ← full type scale with usage examples
  spacing.md           ← spacing scale and layout rules
components/
  glass-card.md        ← glass card specification
  pill-button.md       ← primary pill button (filled + outlined)
  status-pill.md       ← status pills (thriving, attention, flagged)
  bottom-sheet.md      ← rising bottom sheet specification
  device-frame.md      ← 390×844 device frame
  photo-grid.md        ← check-in result photo grid
  progress-bar.md      ← 4-bar foundation progress
motion/
  easings.md           ← cubic-bezier definitions
  timings.md           ← duration and easing map
  principles.md        ← motion principles
interactions/
  checkin-flow.md      ← 6-step check-in flow
  five-interactions.md ← Water, Fertilize, Repot, Prune, Pest
  onboarding-flow.md   ← 6-step onboarding
  plant-profile.md     ← Plant Passport structure
  journal.md           ← Daily Practice + history feed
```

## Provenance

Formalized by Open Design from candidate b7653ef5-e49a-4e74-939a-4ef120dbd251.
