# AsherMod Bio — Design System v2 (PROPOSAL, pending approval)

> **Status:** Proposed direction. `index.html` / `referral.html` are **not yet**
> redesigned. On approval, this file replaces `MASTER.md` as source of truth.
>
> **Primary reference:** Asher-Save (`/storage/emulated/0/Project/Asher-Save/`,
> `styles.css` + `design-system/asher-save/MASTER.md`) — token architecture,
> spacing/radius/motion scales, button/card/header patterns. Palette is
> **adapted, not copied**: Asher-Save's rose `#E11D48` is dropped in favour of
> subtle blue `#2563EB` + violet `#8B5CF6`, and the design is **dark-first**.
>
> **Stack unchanged:** Vanilla HTML/CSS/JS + Tailwind CDN. No new dependencies.

---

## 1. Visual direction: "Midnight Blueprint"

A clean, professional developer-portfolio surface — not a phone-shaped
link column. Deep navy canvas, hairline borders, restrained blue→violet
gradients used only as finishing details (card top-bars, focus, avatar ring),
generous whitespace, one confident type family.

**Personality:** precise, calm, technical. No gamified motion, no glow effects,
no playful rotations — those read as "old template".

### Reference → adaptation map (from Asher-Save, verified in code)

| Asher-Save element | v2 adaptation |
|---|---|
| `--color-*` semantic tokens, light+dark | Same architecture; dark is the designed default, light is derived |
| Dark bg `#0B0F19`, surface `#121A2B`, border `#2A3650` | Kept as the v2 dark core (§2) |
| Rose primary `#E11D48` / `#FB7185` | **Replaced** by blue `#2563EB` + violet `#8B5CF6` |
| `--space-*` 4→64px scale | Kept verbatim |
| Radius sm10/md14/lg20/xl24 | Kept; buttons 12px, cards 20px (§4) |
| `--transition: 200ms cubic-bezier(.2,.7,.3,1)` | Kept as the single motion token |
| `.btn` system (44px min, weight 700, radius 12) | Kept; primary/ghost/icon variants (§5) |
| `.site-header` sticky + blur + border-bottom | Adopted; replaces floating top buttons |
| Hero grid `1.04fr/.96fr` @ ≥980px, eyebrow pill, point chips | Adopted for the profile hero (§6) |
| `.tool-card` (radius-xl, 6px gradient top-bar) | Adopted for profile card + featured projects |
| `.roundel` 44px tinted icon tile | Adopted for link rows and project icons |
| Faint hero grid pattern, masked top | Kept, subtler; rose/blue shapes + dots + rotated highlight **dropped** |
| Hard offset shadow `10px 10px 0 …` | **Dropped** — soft layered shadows only |
| Inter-only type system | Kept (see §3) |

---

## 2. Color tokens

### Dark (primary, designed first)

| Token | Value | Usage |
|---|---|---|
| `--color-background` | `#0B0F19` | Page canvas (Asher-Save dark bg) |
| `--color-surface` | `#121A2B` | Cards, header-adjacent panels |
| `--color-surface-2` | `#172136` | Hover/raised surface |
| `--color-foreground` | `#F8FAFC` | Headings, primary text (≥7:1) |
| `--color-muted-foreground` | `#CBD5E1` | Body secondary text (≥4.5:1) |
| `--color-tertiary` | `#8EA0BC` | Captions, meta (large/small only with care) |
| `--color-muted` | `#1A2338` | Chip/track fills |
| `--color-border` | `#2A3650` | Hairline borders |
| `--color-border-strong` | `#3B4B6B` | Hover borders |
| `--color-accent` | `#2563EB` | Primary CTA, links, focus |
| `--color-accent-hover` | `#1D4ED8` | CTA hover |
| `--color-accent-text` | `#93C5FD` | Accent text on dark |
| `--color-violet` | `#8B5CF6` | Gradient partner only (top-bars, ring) |
| `--color-tint-blue` | `#16223D` | Icon roundels, badges |
| `--color-success` | `#86EFAC` | Notify success |
| `--color-destructive` | `#FCA5A5` | Notify error |
| `--header-bg` | `rgba(11,15,25,.86)` + blur 14px | Sticky header |
| `--card-shadow` | `0 1px 2px rgba(0,0,0,.4), 0 16px 32px -18px rgba(0,0,0,.8)` | Cards (Asher-Save dark) |
| `--focus-ring` | `#93C5FD` | `:focus-visible` 3px outline |

### Light (derived secondary — toggle preserved)

| Token | Value |
|---|---|
| `--color-background` | `#F6F8FC` |
| `--color-surface` / `--color-surface-2` | `#FFFFFF` / `#EFF3FA` |
| `--color-foreground` | `#0F172A` |
| `--color-muted-foreground` | `#475569` |
| `--color-border` / `--color-border-strong` | `#DCE3F0` / `#B9C4DC` |
| `--color-accent` / `--color-accent-text` | `#2563EB` / `#1D4ED8` |
| `--color-tint-blue` | `#DBEAFE` |
| `--card-shadow` | soft navy-tinted, no hard offsets |

### Gradient rule

Blue→violet (`#2563EB → #8B5CF6`) appears **only** in: card top-bars (6px),
avatar ring, text highlight none, focus none. Never as fills for body text or
large backgrounds. Referral card accents stay per-brand (emerald/violet/blue)
but desaturated to 1px-border + tint treatment to match the system.

---

## 3. Typography

One family, weight-driven hierarchy (Asher-Save does exactly this):

| Role | Style |
|---|---|
| Family | `Inter` 400/500/600/700/800 (drop Space Grotesk entirely) |
| Meta/labels | `JetBrains Mono` 500, uppercase, `.12em` — eyebrows' numbers, handles only |
| Hero name/headline | 800, `clamp(2.2rem, 5.4vw, 3.6rem)`, lh 1.07, tracking −0.035em |
| Section titles | 800, 1.5rem, tracking −0.02em |
| Body/lead | 400/500, 0.95–1.125rem, lh 1.65, max 54–60ch |
| Eyebrow pill | 800, .78rem, uppercase, .045em, 1.5px border, surface bg (§5) |
| Buttons/labels | 700, −0.01em, min-height 44px |

`font-display` class is retired; headings use Inter 800 with tight tracking.

---

## 4. Spacing, radius, shadow, motion

- **Spacing:** `--space-xs 4 / sm 8 / md 16 / lg 24 / xl 32 / 2xl 48 / 3xl 64px`
  (Asher-Save scale, verbatim).
- **Container:** `min(100% - 32px, 1080px)`; link list narrows to 640px centred.
- **Radius:** sm 10 / md 14 / lg 20 / xl 24; buttons 12px; chips full-pill.
- **Shadow:** soft layered only (`--card-shadow` above); hover lifts to
  `--card-shadow-hover`. No hard offset shadows, no coloured glows.
- **Motion (one token):** `--transition: 200ms cubic-bezier(.2,.7,.3,1)` —
  colour/border/shadow/transform. Hover: `translateY(-1px)` + border-strong.
  Active: `translateY(0)`. Reveals: IntersectionObserver fade/translate 12px.
  `prefers-reduced-motion` collapses durations (existing block retained).
- **Removed motion:** particle canvas, smoke layers, noise overlay, animated
  avatar ring/glow, shine-sweep on `.link-btn`, bounce easings, typing effect.
  (Static bio text replaces typing; content unchanged.)

---

## 5. Components (new specs; old classes retired/remapped)

| Component | Spec |
|---|---|
| **Header** (new) | Sticky, 68px, `header-bg` blur, hairline bottom border. Brand left: avatar 36px + `AsherMod` 800 tight. Nav centre ≥880px: About / Projects / Links / Referral. Right: theme `icon-btn` 44px + Share ghost button. Replaces `.top-wrapper` floating buttons. |
| **Buttons** | `.btn` 44px/700/radius12; `.btn-primary` accent fill + soft shadow; `.btn-ghost` 1.5px border, transparent; `.icon-btn` 44×44 radius12 surface. Focus: 3px `--focus-ring`. |
| **Eyebrow pill** | Surface bg, 1.5px border, 9px accent square block, uppercase 800 (§3). Section headers: eyebrow + title + lead pattern (Asher-Save hero). |
| **Profile hero** | 2-col grid ≥980px (copy 1.04fr / card .96fr), 1-col below. Left: eyebrow "Independent Developer & Digital Creator", name as H1, lead bio (existing text), point-chips row (Focus areas count / Android & Web / ∞ experiments — factual only). Right: profile card = Asher-Save `.tool-card` pattern: 6px blue→violet top-bar, radius-xl, avatar + name + bio + status row + primary CTA ("Lihat Project" → #projects). Background: faint masked grid + two whisper radial glows (blue 18% α, violet 12% α max). |
| **About** | Two-col on desktop: narrative card + focus/tech chip groups as tinted pills (`.chip` → tint-blue bg, radius-full). No centred text block. |
| **Projects showcase** | Featured = 2-col grid cards with gradient top-bar, badge, tags, arrow link. Other categories = compact rows (roundel icon + title/desc + arrow). Filter = segmented pill group (surface track, active = accent fill). Cards `hidden` per filter (existing JS kept). |
| **Link rows** | Surface card, 1.5px border, radius14, 44px tint roundel icon left, label left-aligned (not centred), chevron/arrow right ghost. Hover: border-strong + surface-2 + shadow-sm. Ripple JS removed. |
| **Donation** | 3 tiles, same card system; brand initials kept, gradients muted to tints. |
| **Modal / Notify / QR** | Restyle only: surface bg, radius-xl, `--card-shadow-hover`, 200ms token. JS unchanged. |
| **Footer** | Hairline top border, muted small text, no italic-only line. |

---

## 6. Layout blueprint

```text
┌ sticky header: [avatar AsherMod]   About Projects Links Referral   [◐][Share] ┐
│  hero: eyebrow pill                                                  ┌─────────┐ │
│        AsherMod (H1)                                                 │ profile │ │
│        lead bio …                                                    │ card w/ │ │
│        [point chips]                                                 │ top-bar │ │
│  ─────────────────────────────────────────────────────────────────── └─────────┘ │
│  About        (narrative card | focus/tech chips)                                │
│  Projects     [segmented filter]                                                 │
│               ┌──────────────┐  ┌──────────────┐  featured grid                 │
│               └──────────────┘  └──────────────┘                                │
│               compact rows for Tools / Side / Experiments                        │
│  Links        (max 640 centred, roundel rows)                                    │
│  Donate Me    (3 tiles)                                                          │
│  footer ───────────────────────────────────────────────────────────────────────── │
└──────────────────────────────────────────────────────────────────────────────────┘
Mobile (<640): single column, nav hidden (brand + actions remain), hero stacks,
featured grid 1-col, filter wraps. Breakpoints: 640 / 880 / 980 / 1024.
```

Breakpoints are tokenised and tested at 375 / 768 / 1024 / 1440, both themes,
`prefers-reduced-motion`, and `lite-mode` (header blur + paper shadows removed,
animations off — existing detection logic kept).

---

## 7. Preserved vs removed

**Preserved (functionality/content/URLs):** all links & URLs, About/Projects
content and filter logic, donation modal + QR + copy, share modal, theme toggle
+ `localStorage['asher-theme']`, secret game easter egg (3-tap avatar), referral
page cards/URLs + `REFERRALS[]` + JSON-LD, SEO/OG/JSON-LD, lite-mode detection,
Tailwind CDN, vanilla stack, deployment (static files, no build).

**Removed/replaced (visual only):** particle canvas, smoke, noise, animated
avatar ring/glow, shine-sweep, typing animation, scroll-top FAB (sticky header
supersedes it), floating top-nav buttons, Space Grotesk, bounce easings,
centred 400px link column, `--bg/--fg/--accent` legacy token names
(renamed to `--color-*`, files updated together).

**`referral.html`:** same tokens/header rhythm/surface cards; topbar becomes
the slim header pattern with back-link. Content and URLs unchanged.

---

## 8. Implementation checklist (on approval)

- [ ] Replace `:root` tokens + fonts in `index.html`, `referral.html` (§2–§4)
- [ ] Rewrite component CSS (§5), retire particle/smoke/ring/shine/FAB code+JS
- [ ] New sticky header markup; remap share/theme handlers (IDs kept)
- [ ] Hero 2-col + profile card; About 2-col; Projects featured grid + rows
- [ ] Link rows with roundels; donation/modal/notify restyle (JS untouched)
- [ ] Verify: 375/768/1024/1440, dark+light, reduced-motion, lite-mode, filter,
      modals, share, secret game, referral links, JSON-LD sync
