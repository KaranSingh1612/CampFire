# contract/06_design.md — look and feel

Calm, editorial, professional. NOT a generic "AI dashboard": no gradients, no glow, no purple/blue accents, no emoji decoration, no glassmorphism, no big hero illustrations.

## Tailwind tokens (tailwind.config.js `theme.extend.colors`)
`cream #F3EEE3` (page bg) · `cream-dark #EAE3D3` (hover) · `paper #FBF8F1` (cards/panels) · `ink #111111` (text, dark buttons) · `ink-soft #4A4A4A` · `ink-muted #8A8578` · `line #D9D2C0` (borders) · `burnt #D9541E` (primary buttons, active item, focus ring) · `burnt-dark #B94517` (hover) · `ok #3F7D4E` · `warn #B7791F` · `bad #B3261E` (status only).
Use ONLY these colours. White text only on `burnt` and `ink` backgrounds.

## Shape and type
Radius: cards `rounded-xl`, big panels `rounded-2xl`, inputs/buttons `rounded-lg`, chips/avatars `rounded-full`. 1px `line` borders, almost no shadows.
Fonts: headings serif (Fraunces from Google Fonts, fallback Georgia), body Inter (fallback system-ui). Sizes 12/14/16/20/28. Weights 400/500/600.

## Components (src/components/ui)
Button (variants: primary burnt, secondary outline ink, ghost; sizes sm/md), Input, Textarea, Select, FormField (label + error + hint), Chip, Badge (ok/warn/bad/neutral), Card, Modal, ConfirmDialog, SlideOver, Toast (simple context provider), Skeleton, EmptyState, Avatar (initials), Tabs.

## Layout details
- App never scrolls as a whole on desktop; each column scrolls on its own. Max width 1440px centred.
- Left bars: 44px rows, icon + label + optional count badge; active = `burnt` 3px left accent + `cream-dark` background. Cubes: 2-column grid of square tiles (`paper`, `line` border, icon on top, label below; hover border becomes `ink`).
- Job card: company name serif 20px; role; chips (package, location, type); deadline line ("Closes in 2 days", `warn` colour when under 48 h, `bad` when passed); eligibility Badge (students: Eligible / Not eligible); bookmark icon top-right; whole card clickable.
- Announcement box: chat-bubble list on `paper`; each bubble shows author name (600 weight; small "TPO" tag in burnt for master admin) and time in muted text; composer at bottom only for A and M.
- Mobile (<1024px): left sidebar becomes a slide-in menu, right column becomes a bottom bar opening full-screen panels, "+ Add" becomes a floating button.

## Accessibility
Labels on inputs, visible focus ring in `burnt`, aria-labels on icon buttons, 44px tap targets, modals close with Esc.
