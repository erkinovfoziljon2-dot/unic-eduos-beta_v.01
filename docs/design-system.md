# Design System — EduOS Beta

## 1. Design Philosophy
EduOS should feel calm, trustworthy, modern, and professional. The interface should help users complete tasks quickly without unnecessary visual noise. The design should feel premium and educational rather than playful or overly corporate.

Core principles:
- clarity over decoration
- consistency over novelty
- simplicity over complexity
- trust through restraint
- usability first, visual flair second
- mobile-first and accessible by default

The visual language should resemble refined productivity tools: calm surfaces, strong information hierarchy, precise spacing, and thoughtful interaction states.

## 2. Color System

### Primary Colors
Use a deep, professional blue as the primary brand color.
- Primary 500: #2563EB
- Primary 600: #1D4ED8
- Primary 700: #1E40AF
- Primary 100: #DBEAFE

This color should be used for primary actions, active states, links, and key interface emphasis.

### Secondary Colors
Use a neutral slate family for the broader interface.
- Slate 50: #F8FAFC
- Slate 100: #F1F5F9
- Slate 400: #94A3B8
- Slate 600: #475569
- Slate 900: #0F172A

Secondary colors support structure, backgrounds, and calm contrast.

### Success
- Success 500: #16A34A
- Success 100: #DCFCE7

Use for completed states, successful actions, and positive feedback.

### Warning
- Warning 500: #D97706
- Warning 100: #FEF3C7

Use for caution, pending states, and attention-worthy but non-critical issues.

### Danger
- Danger 500: #DC2626
- Danger 100: #FEE2E2

Use for destructive actions, validation failures, and critical alerts.

### Information
- Info 500: #0284C7
- Info 100: #E0F2FE

Use for informational messages, hints, and neutral highlights.

### Background
- Background Base: #F8FAFC
- Background Elevated: #FFFFFF

### Surface
- Surface Default: #FFFFFF
- Surface Muted: #F8FAFC
- Surface Raised: #F8FAFC

### Borders
- Border Default: #E2E8F0
- Border Strong: #CBD5E1

### Text Colors
- Text Primary: #0F172A
- Text Secondary: #475569
- Text Tertiary: #64748B
- Text Inverse: #FFFFFF

### Dark Mode Palette
Dark mode should be supported as a system feature, not an afterthought.
- Background: #0B1220
- Surface: #111827
- Surface Elevated: #1F2937
- Text Primary: #F8FAFC
- Text Secondary: #CBD5E1
- Border: #334155
- Primary: #60A5FA

## 3. Typography

### Primary Font
Use Inter as the primary font.

### Fallback Font
Use system sans-serif fonts as fallback.

### Heading Scale
- H1: 32px / 40px / Semibold
- H2: 24px / 32px / Semibold
- H3: 20px / 28px / Semibold
- H4: 16px / 24px / Medium
- H5: 14px / 20px / Medium

### Body Text
- Body Large: 16px / 24px / Regular
- Body Medium: 14px / 20px / Regular
- Body Small: 13px / 18px / Regular

### Caption
- 12px / 16px / Medium

### Button Text
- 14px / 20px / Medium

### Line Heights
- Headings: 1.2 to 1.3
- Body: 1.5
- Caption: 1.4

### Font Weights
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

## 4. Spacing System
Use an 8px spacing system consistently.

### Margins and Padding
- 8px base unit
- 16px for standard spacing
- 24px for grouped sections
- 32px for larger layout separation

### Containers
- Max content width should stay readable and structured
- Use generous whitespace around content blocks
- Avoid cramped layouts in dense interfaces

### Grid
- Use a 12-column grid on larger screens
- Use a simpler single-column flow on mobile
- Ensure alignment remains consistent across breakpoints

### Responsive Spacing
- mobile: compact spacing with slightly tighter rhythm
- tablet: moderate spacing
- desktop: fuller spacing for comfort and scanability

## 5. Component Standards

### Buttons
- Primary buttons should use the primary brand color
- Secondary buttons should use neutral surfaces with strong borders
- Tertiary buttons should be text-based and low emphasis
- All buttons should have clear hover, focus, and pressed states
- Avoid overly large buttons on mobile

### Inputs
- Inputs should have clear labels, visible borders, and predictable states
- Focus states must be obvious and accessible
- Invalid states should be clearly communicated without relying on color alone
- Use rounded corners that feel modern but not playful

### Dropdowns
- Dropdowns should feel lightweight and predictable
- Use clear labels, proper alignment, and accessible keyboard support
- Avoid cluttered menus with too many choices at once

### Cards
- Cards should communicate one clear unit of information or action
- Use subtle elevation, consistent borders, and calm spacing
- Avoid visual overstatement

### Tables
- Tables should prioritize readability and alignment
- Keep headers clear and consistent
- Use row spacing that feels calm and organized
- Avoid dense or overly decorative table styling

### Modals and Dialogs
- Modals should focus the user’s attention without feeling intrusive
- Use clear titles, concise bodies, and obvious actions
- Support keyboard dismissal and focus management

### Badges
- Badges should be used sparingly and consistently
- Use them to identify states, categories, or statuses
- Ensure contrast and clarity remain high

### Avatars
- Avatars should support identity quickly and clearly
- Use initials or simple image treatments consistently
- Maintain strong visual balance in lists and profiles

### Tabs
- Tabs should support clear switching between related views
- Keep labels concise and predictable
- Use active states that are visually distinct but subdued

### Navigation
- Navigation should be simple and predictable
- Use clear hierarchy and distinct active states
- Support both compact mobile navigation and expanded desktop navigation

### Sidebar
- The sidebar should be calm and structured
- Group related navigation logically
- Keep the current section highly visible

### Topbar
- The topbar should provide orientation, context, and actions
- Keep it visually light but clear
- Avoid overcrowding with unnecessary controls

### Pagination
- Pagination should remain simple and easy to understand
- Use clear previous and next actions and current page indication

### Breadcrumbs
- Breadcrumbs should help users understand location within the product
- Keep them compact and informative

### Empty States
- Empty states should guide the user clearly
- Provide a simple explanation and an obvious next action where possible

### Loading States
- Loading states should feel smooth and calm
- Avoid flashy spinners unless necessary
- Prefer subtle skeletons or progressive loading where appropriate

### Error States
- Error states should explain the problem clearly and offer a path forward
- Do not rely solely on red color to communicate the issue

## 6. Responsive Rules

### Breakpoints
- Mobile: 320px to 767px
- Tablet: 768px to 1023px
- Desktop: 1024px and above

### Mobile-First Principles
- design for small screens first
- keep layouts simple and focused
- prioritize primary actions and critical content
- avoid cluttered headers and dense forms

### Tablet Behavior
- expand spacing and content density gradually
- support side-by-side layouts where appropriate
- preserve touch-friendly controls

### Desktop Behavior
- make better use of horizontal space
- show supporting information and secondary actions without overwhelming the main task
- maintain the same visual language and hierarchy as mobile

## 7. Accessibility Rules
- Maintain at least WCAG AA contrast levels
- Ensure all interactive elements are keyboard accessible
- Provide visible focus states for links, buttons, and inputs
- Use semantic structure for headings, lists, and navigation
- Support screen readers through meaningful labels and ARIA where needed
- Ensure touch targets are at least 44x44px
- Do not rely on color alone to communicate status or meaning

## 8. Animation Rules
Animations should be subtle and purposeful.

### Hover
- use gentle transitions with short durations
- avoid dramatic elevation changes

### Click
- feedback should be immediate and calm
- pressed states should remain clear and accessible

### Loading
- loading feedback should be unobtrusive and predictable
- prefer quiet transitions over busy motion

### Transitions
- use short, smooth durations such as 150ms to 250ms
- keep easing simple and natural

### Modals and Notifications
- enter and exit smoothly without distracting from the task
- maintain clarity and avoid excessive motion

## 9. UI Principles
- Make the product feel calm, clear, and dependable
- Keep the interface minimal but not empty
- Design for task completion, not decoration
- Use hierarchy to guide attention effectively
- Maintain visual consistency across all modules
- Make every screen understandable on first glance
- Respect accessibility and inclusive interaction patterns

## 10. Future Expansion Notes
The design system should be flexible enough to support new modules, new roles, and future product growth. It should scale across dashboards, forms, reports, admin experiences, and mobile interfaces without becoming inconsistent. New patterns should be added only when they solve a real reuse need and fit the existing system.

The system should remain durable over time by favoring restraint, clarity, and consistency over trend-driven experimentation.
