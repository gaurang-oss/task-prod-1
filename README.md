# Task: Replicate Figma Design Using Antigravity Prompt Engineering

## Objective

https://drive.google.com/file/d/1mkwuMyIuSuVNmeez8kxuj_mYWiBWYeKO/view?usp=sharing


Follow the provided Figma design and recreate it as accurately as possible using Antigravity through structured prompt engineering. The goal is to achieve pixel-perfect visual parity with the original design while maintaining clean component structure and responsive behavior.

---

# Deliverables

* Fully replicated UI matching the Figma design
* Responsive layouts where applicable
* Reusable component structure
* Proper spacing, typography, colors, and interactions
* Documentation of prompts used during the process

---

# Step-by-Step Process

## 1. Analyze the Figma File

* Open the Figma design.
* Review all screens, flows, and interactions.
* Understand the overall design system.
* Identify reusable patterns and components.

### Checklist

* [ ] Pages reviewed
* [ ] User flow understood
* [ ] Components identified
* [ ] Responsive behavior noted

---

## 2. Extract Design Tokens

Document:

* Colors
* Typography
* Font weights
* Font sizes
* Border radius
* Shadows
* Spacing system
* Grid structure

### Output

Create a design token inventory before writing prompts.

---

## 3. Map Component Hierarchy

Break the design into:

* Layouts
* Sections
* Components
* Sub-components

Example:

Page
├── Header
│ ├── Logo
│ ├── Navigation
│ └── CTA
├── Hero
├── Features
└── Footer

---

## 4. Create Component Inventory

List every unique component:

* Buttons
* Cards
* Inputs
* Modals
* Navigation
* Tables
* Badges
* Dropdowns

Avoid generating entire pages immediately.

---

## 5. Start With Global Layout Prompt

First prompt should establish:

* Framework
* Design language
* Responsiveness
* Layout constraints

Example:

> Create a responsive application matching the attached Figma design. Use reusable components, modern CSS practices, consistent spacing, and exact typography. Follow an 8px spacing system and maintain pixel-perfect alignment.

---

## 6. Generate Foundation Components

Generate:

* Button system
* Typography system
* Color system
* Layout containers

Verify before proceeding.

---

## 7. Build Navigation

Prompt only for navigation.

Example:

> Create the top navigation exactly as shown in Figma. Match spacing, typography, hover states, active states, logo positioning, and responsiveness.

Review output.

Refine if needed.

---

## 8. Build Sections Independently

Generate one section at a time.

Never prompt:

> Build entire application.

Instead:

> Build Hero Section

then

> Build Feature Section

then

> Build Footer

etc.

---

## 9. Compare Against Figma

After each generation:

* Compare dimensions
* Compare spacing
* Compare typography
* Compare alignment

Document mismatches.

---

## 10. Use Corrective Prompts

Example:

> Adjust hero section. Increase top padding to 96px. Reduce headline width to match Figma. Align CTA buttons 16px apart.

Be extremely specific.

---

## 11. Extract Exact Measurements

Use Figma inspection mode.

Capture:

* Widths
* Heights
* Margins
* Paddings
* Gap values

Feed exact values to Antigravity.

Example:

> Set card width to 384px, height to 240px, border radius 24px, shadow matching Figma.

---

## 12. Build Reusable Components

Ensure repeated patterns become reusable.

Example:

* Card component
* Button component
* Modal component

Avoid duplicate implementations.

---

## 13. Validate Typography

Verify:

* Font family
* Weight
* Line height
* Letter spacing
* Text hierarchy

Prompt corrections where necessary.

---

## 14. Validate Colors

Check:

* Backgrounds
* Borders
* Text colors
* Hover states

Match Figma values exactly.

---

## 15. Add Interactive States

Implement:

* Hover
* Active
* Focus
* Disabled

Prompt example:

> Implement all button states exactly as represented in the Figma design system.

---

## 16. Test Responsiveness

Generate responsive adjustments.

Prompt:

> Make the layout responsive for desktop, tablet, and mobile while preserving visual hierarchy from Figma.

Validate manually.

---

## 17. Pixel-Perfect Refinement Pass

Review:

* Alignment
* Overflow issues
* Visual inconsistencies
* Component spacing

Generate targeted refinement prompts.

---

## 18. Perform Screen-by-Screen Audit

For each screen:

* Layout
* Components
* States
* Responsiveness

Sign off before moving forward.

---

## 19. Conduct Final Design Review

Compare:

* Figma screenshot
* Generated implementation

Identify remaining gaps.

Create final correction prompts.

---

## 20. Document Final Prompt Set

Maintain a record of:

* Initial prompts
* Refinement prompts
* Correction prompts
* Final successful prompts

### Documentation Template

```markdown
Component: Hero Section

Initial Prompt:
...

Issues Found:
...

Correction Prompt:
...

Final Result:
Approved
```

---

# Best Practices

### Do

* Work component-by-component
* Use exact Figma measurements
* Use highly specific prompts
* Review every generation
* Iterate frequently

### Don't

* Generate entire application in one prompt
* Use vague instructions
* Skip measurement validation
* Ignore responsiveness
* Accept approximate layouts

---

# Success Criteria

The task is complete when:

* UI matches Figma with high visual accuracy
* Components are reusable
* Responsive behavior is correct
* Design tokens match source design
* No major visual deviations remain
* Final implementation passes pixel-perfect review against Figma screenshots.
