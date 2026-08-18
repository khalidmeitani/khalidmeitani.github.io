---
name: "Khalid Meitani Research Portfolio"
description: "An evidence-first editorial portfolio for material-driven soft robotics."
colors:
  signal-green: "#b8ed5d"
  research-green: "#275f3f"
  forest: "#173e2b"
  ink: "#14231b"
  muted-ink: "#526058"
  paper: "#f4f7f3"
  paper-deep: "#e7eee8"
  surface: "#fbfcfa"
  night: "#0b1711"
  night-soft: "#13261b"
  dark-ink: "#eef4ef"
  dark-muted: "#afbbb3"
  dark-paper: "#0d1511"
  dark-paper-deep: "#15221b"
  dark-surface: "#1b2921"
  dark-accent: "#86ad78"
  dark-forest: "#c6e6ce"
typography:
  display:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "clamp(53px, 6.25vw, 88px)"
    fontWeight: 500
    lineHeight: 0.96
    letterSpacing: "-0.045em"
  headline:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "clamp(48px, 6vw, 78px)"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.045em"
  title:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "clamp(35px, 4vw, 54px)"
    fontWeight: 500
    lineHeight: 1.02
    letterSpacing: "-0.045em"
  body:
    fontFamily: "IBM Plex Sans, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "IBM Plex Sans, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "normal"
  technical-label:
    fontFamily: "IBM Plex Mono, SFMono-Regular, Consolas, monospace"
    fontSize: "9px"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.05em"
rounded:
  visual-mobile: "14px"
  surface: "18px"
  pill: "999px"
  circle: "50%"
components:
  button-signal:
    backgroundColor: "{colors.signal-green}"
    textColor: "{colors.night}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "11px 20px"
    height: "52px"
  button-ghost:
    backgroundColor: "color-mix(in srgb, #e7eee8 58%, transparent)"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "11px 20px"
    height: "52px"
  project-action:
    backgroundColor: "transparent"
    textColor: "{colors.muted-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "9px 15px"
    height: "43px"
  artifact-card:
    backgroundColor: "{colors.night-soft}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.surface}"
  navigation:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    padding: "0"
  research-step:
    backgroundColor: "{colors.paper-deep}"
    textColor: "{colors.ink}"
    padding: "26px 24px 28px"
  project-evidence-story:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
  publication-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    padding: "24px 0"
---

# Design System: Khalid Meitani Research Portfolio

## Overview

**Creative North Star: "The Materials Lab Folio"**

The Materials Lab Folio treats the portfolio as an edited record of physical investigation: calm paper-like fields, precise research typography, and real prototypes presented as the dominant visual evidence. It feels academically rigorous without resembling a generic CV, and technically capable without borrowing the visual language of a software startup.

The interface is moderately spacious and quiet. Editorial serif headlines establish inquiry and authorship; the sans serif carries explanation; monospaced labels identify experimental states and metadata. One electric green signal is reserved for actions and high-value research cues, while tactile neutral surfaces keep photographs, figures, and findings in the foreground.

**Key Characteristics:**

- Research artifacts lead before decoration.
- Editorial type and engineering labels share one clear hierarchy.
- A restrained green signal creates focus across warm, low-chroma neutrals.
- Light and dark themes preserve the same evidence-first relationships.
- Motion communicates state or material response and respects reduced-motion preferences.

## Colors

The palette pairs paper and forest neutrals with one rare, high-energy signal drawn from laboratory markers and active instrumentation.

### Primary

- **Instrument Signal:** The bright yellow-green marks primary actions, selections, visible focus, and a small number of high-value research cues.
- **Research Green:** The deep green carries linked titles, metrics, and authored emphasis while retaining an academic tone.

### Neutral

- **Pressed Ink:** The principal text color on light surfaces.
- **Graphite Note:** Supporting copy, metadata, and secondary navigation.
- **Lab Paper:** The main page field; it should feel soft and matte rather than pure white.
- **Pressed Paper:** Section differentiation and quiet control backgrounds.
- **Clean Specimen Surface:** Raised light surfaces and cards.
- **Darkroom Field:** The deepest background and the foreground color against the signal green.
- **Darkroom Surface:** Dark artifact cards and layered technical panels.
- **Dark Mode Ink and Paper:** Theme-specific inversions retain soft contrast instead of becoming pure black and white.

**The One Signal Rule.** Instrument Signal is the only high-chroma accent; use it for interaction, selection, or a research cue, never as broad decoration.

**The Evidence Contrast Rule.** Photographs and diagrams may be visually rich, but their surrounding surfaces stay low-chroma so the evidence remains primary.

## Typography

**Display Font:** Source Serif 4 (with Georgia and serif fallbacks)  
**Body Font:** IBM Plex Sans (with system sans-serif fallback)  
**Label/Mono Font:** IBM Plex Mono (with SFMono-Regular, Consolas, and monospace fallbacks)

**Character:** Source Serif 4 supplies an authored, research-editorial voice. IBM Plex Sans keeps explanations legible and contemporary, while IBM Plex Mono is reserved for measurements, phases, and compact technical metadata.

### Hierarchy

- **Display** (500, responsive 53-88px, 0.96): Hero thesis only; compact line spacing gives the opening claim authority.
- **Headline** (500, responsive 48-78px, approximately 1): Major section introductions.
- **Title** (500, responsive 35-54px, 1.02): Project and evidence titles.
- **Body** (400, 16px, 1.65): Explanations and narrative copy, generally constrained to readable measures around 58-65 characters.
- **Label** (600, 11px, 1.4): Navigation, action text, and compact authored metadata without ornamental tracking.
- **Technical Label** (500, 9px, 0.05em tracking): Experimental stages, metrics, and system annotations; uppercase is appropriate only when the content behaves as instrumentation.

**The Three Voices Rule.** Serif asks the research question, sans serif explains it, and mono labels the experiment; do not substitute one role merely for variety.

## Layout

The main shell is capped at 1180px with 24px side gutters, tightening to 16px on small screens. Large sections use generous responsive vertical padding so dense evidence can breathe without making the overall page sparse.

The first viewport uses a two-column thesis-and-artifact composition, with a slightly wider copy column and a layered prototype field. At 1000px it becomes a single column. Selected projects use a 12-column system: the lead project spans the full width and subsequent evidence stories form a balanced pair; by 900px each story stacks, and by 680px metrics become single-column lists. The research process begins as four equal steps and collapses to a vertical sequence on small screens.

The implemented responsive thresholds are 1000px for primary composition changes, 900px for navigation and evidence stacking, and 680px for compact mobile rhythm. Japanese and Arabic switch to language-appropriate font stacks, and Arabic mirrors directional layout without reversing numeric or media controls.

**The Artifact First Test.** In every major composition, the research claim and its supporting artifact must be understandable before decorative atmosphere is considered.

## Elevation & Depth

Depth is a hybrid of tonal layering and one ambient surface shadow. Most structure comes from paper tone changes and 1px dividers; shadows are reserved for image-bearing surfaces and the scrolled header, where separation has a functional purpose.

### Shadow Vocabulary

- **Artifact Lift** (`0 22px 60px rgba(22, 54, 38, 0.12)`): Used on portrait and prototype-image surfaces in light mode; the dark-mode equivalent is `0 22px 60px rgba(0, 0, 0, 0.3)`.
- **Header Separation** (`0 14px 38px color-mix(in srgb, var(--night) 10%, transparent)`): Appears only after the sticky header has scrolled over content.

**The Flat-by-Default Rule.** Textual and structural surfaces remain flat; elevation belongs to physical evidence or a necessary overlapping navigation state.

## Shapes

The form language uses gently tactile 18px corners on meaningful media and section surfaces, 14px on compact mobile visual cards, and full pills on controls. Portraits, identity marks, and icon-only controls may be circular. Dividers and borders remain 1px so structure reads as precise rather than ornamental.

**The Contained Softness Rule.** Rounded corners belong to objects that feel held or actionable; do not round every row, paragraph, or section wrapper.

## Components

### Buttons

- **Shape:** Primary and secondary calls to action are full pills with a minimum 52px height; project actions are compact 43px pills.
- **Primary:** Instrument Signal with Darkroom text and confident compact padding; the contact action uses the same assignment.
- **Hover / Focus:** Hover lightens or fills the control, active state compresses slightly, and keyboard focus uses a 2px Instrument Signal outline with 4px offset.
- **Ghost:** A translucent Pressed Paper fill with a precise neutral border; it gains stronger paper tone and green border on hover.

### Cards / Containers

- **Corner Style:** Tactile surface radius (18px), reduced to 14px for the compact mobile artifact collage.
- **Background:** Image cards use Darkroom Surface beneath their media; research and contact sections use Pressed Paper in the final light theme.
- **Shadow Strategy:** Only evidence-bearing media receives Artifact Lift.
- **Border:** A single low-contrast 1px line; hover may shift it to Research Green.
- **Internal Padding:** Research steps use approximately 24px, with larger spacing reserved for section framing.

### Navigation

The sticky header uses body sans typography, subdued default links, a 1px active underline, compact pill language controls, and a circular theme control. On mobile, navigation becomes a paper-toned overlay with the same hierarchy and a stronger separation shadow.

### Research Process

Four equal evidence steps combine a technical index, an editorial title, a short explanation, and an output label. Hover movement is limited to 3px in the final theme and removed when reduced motion is requested.

### Project Evidence Story

Each story pairs a 4:3 artifact image with an editorial title, concise deck, three-part metric strip, and compact actions. The lead story receives more width; later stories remain peers. Media zoom is subtle and never substitutes for an explicit link or caption.

### Publication Row

Publication entries are separated by 1px lines rather than isolated cards. Group titles use a small sans label in Research Green so chronology and evidence stay easy to scan.

## Do's and Don'ts

### Do:

- **Do** lead project and section openings with real prototype photography, figures, or measured outcomes.
- **Do** preserve the single-accent hierarchy across light, dark, Japanese, and Arabic presentations.
- **Do** use 1px dividers and tonal changes before adding another shadow.
- **Do** keep visible keyboard focus and reduced-motion behavior on every interactive addition.

### Don't:

- **Don't** introduce extra saturated accent colors, glossy gradients, or startup-style neon decoration.
- **Don't** turn every content block into a floating rounded card.
- **Don't** use monospaced type for prose or serif type for compact instrumentation labels.
- **Don't** fabricate research metrics, endorsements, or decorative evidence to fill a layout.
