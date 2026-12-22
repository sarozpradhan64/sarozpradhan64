---
name: saroj-pradhan-design-system
description: Apply Saroj Pradhan's enhanced portfolio-inspired visual identity, design tokens, responsive layouts, components, accessibility standards, and adaptive light/dark themes to frontend applications.
---

# Saroj Pradhan Design System

## 1. Purpose

Create polished, professional, modern digital experiences based on the visual identity of:

https://www.sarojpradhan.com.np/

The objective is to preserve the original portfolio's professional identity while improving visual consistency, hierarchy, usability, accessibility, and implementation quality.

This design system is the primary design reference whenever this skill is activated.

Do not blindly copy the original website. Improve it without losing its identity.

## 2. Design Philosophy

Follow these principles:

- Professional and sophisticated.
- Minimal but not visually empty.
- Modern engineering aesthetic.
- Strong typography and visual hierarchy.
- Consistent spacing and alignment.
- Clear content presentation.
- Subtle interactions and animations.
- Performance-first implementation.
- Mobile-first responsive layouts.
- Accessible by default.

Avoid:
- Excessive gradients.
- Unnecessary glassmorphism.
- Random decorative elements.
- Oversized rounded cards everywhere.
- Excessive shadows.
- Inconsistent border radii.
- Unnecessary animations.
- Generic AI-generated landing page aesthetics.
- Repeated use of the same card layout for every section.

## 3. Reference Website

Primary reference:
https://www.sarojpradhan.com.np/

Preserve the original content identity:

1. Home / Introduction
2. About Me
3. Services
4. Tech Stack
5. Featured Projects
6. Latest Blogs
7. Contact

The portfolio communicates software engineering, scalable applications, performance, usability, AI integration, and professional development services.

When redesigning the portfolio, retain its information architecture unless the user explicitly requests structural changes.

## 4. Design Tokens

Use centralized design tokens. Never scatter arbitrary colors, spacing values, shadows, and radii throughout the application.

### 4.1 Color system

Verified against the live reference website (`https://www.sarojpradhan.com.np/`):
- Primary brand (`--primary`): `#6244C5` (with `linear-gradient(135deg, #6244C5 0%, #8B5CF6 100%)` for primary CTA buttons and `#FFFFFF` text)
- Secondary accent (`--secondary`): `#F5A14D`
- Dark surfaces (`--dark` / `--dark-lighter`): `#020617` / `#0F172A`
- Light background (`--light`): `#F8FAFC`

```css
:root {
  color-scheme: light;

  /* Brand */
  --color-brand: #6244C5;
  --color-brand-hover: #5236B0;
  --color-brand-light: #8B5CF6;
  --color-brand-soft: #F3F0FF;
  --color-accent: #F5A14D;

  /* Background */
  --color-background: #F8FAFC;
  --color-surface: #FFFFFF;
  --color-surface-secondary: #F1F5F9;

  /* Typography */
  --color-text-primary: #0F172A;
  --color-text-secondary: #475569;
  --color-text-muted: #64748B;
  --color-text-inverse: #FFFFFF;

  /* Borders */
  --color-border: #E2E8F0;
  --color-border-strong: #CBD5E1;

  /* Feedback */
  --color-success: #15803D;
  --color-warning: #B45309;
  --color-danger: #DC2626;
  --color-info: #6244C5;

  /* Effects */
  --shadow-sm: 0 1px 2px rgba(15,23,42,.05);
  --shadow-md: 0 8px 24px rgba(98,68,197,.22);
  --shadow-lg: 0 16px 40px rgba(15,23,42,.14);
}

[data-theme="dark"] {
  color-scheme: dark;

  --color-brand: #6244C5;
  --color-brand-hover: #7C5CE6;
  --color-brand-light: #8B5CF6;
  --color-brand-soft: #1E1638;
  --color-accent: #F5A14D;

  --color-background: #020617;
  --color-surface: #0F172A;
  --color-surface-secondary: #1E293B;

  --color-text-primary: #F8FAFC;
  --color-text-secondary: #CBD5E1;
  --color-text-muted: #94A3B8;
  --color-text-inverse: #0F172A;

  --color-border: #1E293B;
  --color-border-strong: #475569;

  --shadow-sm: 0 1px 2px rgba(0,0,0,.20);
  --shadow-md: 0 10px 30px -10px rgba(0,0,0,.50);
  --shadow-lg: 0 16px 40px rgba(0,0,0,.50);
}
```

Rules:
- Use semantic tokens instead of hardcoded colors.
- Maintain sufficient text contrast.
- Ensure hover, active, disabled, and focus states work in both themes.
- Avoid pure black backgrounds as the default dark surface.
- Never use opacity as a substitute for proper contrast.
- Preserve brand colors consistently across the application.

### 4.2 Typography

The live reference website uses `Poppins` (body/UI) and `Righteous` (display accents). Use `Poppins` when available, or `Inter` as the modern sans-serif fallback in existing apps.

```css
:root {
  --font-sans: "Poppins", "Inter", system-ui, sans-serif;

  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
  --text-5xl: 3rem;
  --text-6xl: 3.75rem;

  --font-regular: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;

  --leading-tight: 1.15;
  --leading-normal: 1.5;
  --leading-relaxed: 1.7;
}
```

Typography rules:
- Use strong headings and readable body text.
- Avoid excessively bold paragraphs.
- Keep paragraph line lengths comfortable.
- Use consistent heading hierarchy.
- Use restrained letter spacing.
- Avoid unnecessary uppercase text.
- Use responsive typography with `clamp()` when appropriate.

### 4.3 Spacing

Use a consistent 4px-based spacing scale.

```css
:root {
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-20: 5rem;
  --space-24: 6rem;
}
```

Rules:
- Keep consistent vertical rhythm.
- Avoid random margin values.
- Maintain consistent section spacing.
- Use tighter spacing for related content.
- Use larger spacing between independent sections.

### 4.4 Layout

```css
:root {
  --container-sm: 640px;
  --container-md: 768px;
  --container-lg: 1024px;
  --container-xl: 1200px;
  --container-2xl: 1320px;

  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-full: 9999px;

  --transition-fast: 150ms ease;
  --transition-normal: 250ms ease;
  --transition-slow: 350ms ease;
}
```

Use centered containers, consistent gutters, CSS Grid, and Flexbox.

Avoid unnecessary fixed widths.

## 5. Component Standards

Create reusable components with consistent variants.

### Navigation
- Clear logo/name placement.
- Consistent navigation spacing.
- Visible active state.
- Responsive mobile navigation.
- Accessible keyboard interaction.
- Theme toggle when adaptive themes are enabled.

### Hero section
- Clear introduction and professional identity.
- Strong heading hierarchy.
- Short supporting description.
- Primary and secondary calls to action.
- Balanced text and image placement.
- Avoid excessive decorative backgrounds.

### Section headings
- Consistent heading hierarchy.
- Optional eyebrow labels.
- Supporting descriptions.
- Predictable vertical spacing.

### Buttons

Support:
- Primary (`#6244C5` solid or `linear-gradient(135deg, #6244C5 0%, #8B5CF6 100%)` on web, `#FFFFFF` text, `16px` / `rounded-2xl` radius, `--shadow-md`)
- Secondary
- Outline (`transparent` background, `--color-border-strong` border, `16px` radius)
- Ghost
- Destructive

Every button needs:
- Hover state.
- Active state.
- Focus-visible state.
- Disabled state.
- Appropriate touch target.

### Cards

Support:
- Default
- Elevated
- Outlined
- Interactive

Card rules:
- Consistent padding.
- Consistent radius.
- Clear content hierarchy.
- Restrained shadows.
- No unnecessary nesting.
- Interactive cards must communicate clickability.

### Project showcase

Each project should support:
- Project image or preview.
- Project name.
- Organization/client where applicable.
- Short description.
- Technology labels.
- Project link.
- Optional project status.

Use consistent image ratios and avoid distorting screenshots.

### Service cards

Include:
- Relevant icon.
- Service title.
- Short description.
- Optional supporting details.

Avoid excessive icon decoration.

### Technology badges

Use compact, consistent technology labels.

Do not make every technology badge a large colored button.

### Blog cards

Include:
- Thumbnail.
- Category.
- Article title.
- Short excerpt.
- Publication date when available.
- Read-more link.

### Forms

Include:
- Visible labels.
- Helpful placeholders.
- Validation feedback.
- Clear error states.
- Submission/loading states.
- Success confirmation.

### Loading States (Layout-Oriented Skeletons)

Prefer layout-oriented skeleton placeholders over centered loading spinners for initial page, list, card, and detail loading states:
- Match the geometry, spacing, and card structure of the real content so layout shift is minimized when data resolves.
- Use theme-aware surface/subtle tokens (`--color-surface-secondary`) for skeleton blocks.
- Keep pulse/shimmer animations subtle and disable animation when `prefers-reduced-motion` is enabled.
- Reserve inline spinners strictly for compact action triggers (such as a button's `loading` state).

## 6. Responsive Design

Use mobile-first CSS.

Suggested breakpoints:

```css
/* Mobile: default */
@media (min-width: 640px) {}

/* Tablet */
@media (min-width: 768px) {}

/* Desktop */
@media (min-width: 1024px) {}

/* Large desktop */
@media (min-width: 1280px) {}
```

Rules:

Mobile:
- Single-column content where appropriate.
- Readable typography.
- No horizontal overflow.
- Touch-friendly navigation.
- Properly scaled images.
- Comfortable side padding.

Tablet:
- Introduce two-column layouts where useful.
- Adjust card grids.
- Maintain readable content widths.

Desktop:
- Use balanced multi-column layouts.
- Avoid excessively wide text.
- Maintain consistent alignment.
- Preserve visual hierarchy.

Never simply shrink the desktop design to fit mobile.

## 7. Adaptive Theme

Support three preferences:
- Light
- Dark
- System

Requirements:
- Centralized theme tokens.
- Consistent theme switching.
- Correct text and background contrast.
- Theme-aware borders, shadows, forms, and cards.
- Avoid flashing the wrong theme during initial loading.
- Persist the user's theme preference where appropriate.

Prefer CSS custom properties and semantic theme tokens.

## 8. Interaction and Motion

Use subtle transitions.

Allowed:
- Button hover feedback.
- Card elevation changes.
- Navigation transitions.
- Subtle entrance animations.
- Small icon transitions.
- Smooth scrolling when appropriate.

Avoid:
- Excessive parallax.
- Constant floating animations.
- Distracting background effects.
- Large movement on hover.
- Animations that block interaction.

Respect `prefers-reduced-motion`.

## 9. Accessibility

Follow WCAG 2.2 AA as the target.

Requirements:
- Semantic HTML.
- Correct heading order.
- Keyboard navigation.
- Visible focus indicators.
- Accessible labels.
- Appropriate image alternative text.
- Sufficient color contrast.
- Accessible modal and navigation behavior.
- No color-only status communication.

## 10. Performance

Performance is part of the design system.

Requirements:
- Optimize images.
- Use modern image formats where supported.
- Lazy-load below-the-fold images.
- Prioritize the main hero image where appropriate.
- Avoid unnecessary JavaScript.
- Prevent layout shifts.
- Use efficient CSS.
- Avoid excessive animation and rendering work.
- Maintain responsive image sizing.

## 11. Implementation Rules

Before implementing any UI:

1. Inspect the existing project.
2. Identify its framework and styling architecture.
3. Inspect existing reusable components.
4. Inspect the live portfolio reference.
5. Identify the existing visual identity.
6. Map the design tokens to the project.
7. Plan component reuse.
8. Implement incrementally.
9. Validate desktop and mobile layouts.
10. Check light and dark themes.

Do not:
- Replace the project's framework unnecessarily.
- Rewrite working business logic for visual changes.
- Introduce unnecessary dependencies.
- Duplicate components.
- Create random design tokens.
- Introduce inconsistent UI patterns.
- Remove existing features without authorization.

## 12. Quality Checklist

Before completing work, verify:

- [ ] Consistent color usage.
- [ ] Consistent typography.
- [ ] Consistent spacing.
- [ ] Consistent border radii.
- [ ] Reusable components.
- [ ] Responsive layouts.
- [ ] Light theme support.
- [ ] Dark theme support.
- [ ] Keyboard accessibility.
- [ ] Hover and focus states.
- [ ] No horizontal overflow.
- [ ] Optimized images.
- [ ] No unnecessary animations.
- [ ] No console errors.
- [ ] Existing functionality preserved.

## 13. Final Principle

Every interface should look intentionally designed, not assembled from unrelated components.

Maintain the professional, modern engineering identity of Saroj Pradhan while prioritizing usability, clarity, consistency, accessibility, and performance.

When uncertain, inspect the reference website and existing project before inventing a new visual pattern.
