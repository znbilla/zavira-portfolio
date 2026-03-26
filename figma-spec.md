# Figma Spec — Portfolio Website (Ava Voss)
> Use this document to manually recreate the portfolio in Figma.
> Canvas size: **1440px wide** (desktop). All measurements in px unless noted.

---

## 1. Design Tokens

### Colors
| Name | Hex | Usage |
|---|---|---|
| Blue | `#1A48A0` | Primary accent, links, borders |
| Yellow | `#FFEE15` | CTA buttons, highlights, marquee bg |
| Red | `#F1060B` | Hover states, accent shape, metric |
| Background | `#F5F4EF` | Page background (named `--black` in code) |
| Text | `#0D0D0D` | Body text (named `--white` in code) |
| Gray | `#666666` | Secondary text, labels |
| Off-white card | `#FFFFFF` | Cards and form inputs |
| Section alt bg | `#ECEAE4` | Work, Skills, Contact sections |
| Skill block alt | `#F8F7F2` | Skill block background |

### Typography
| Style Name | Font | Weight | Size | Line Height | Letter Spacing | Usage |
|---|---|---|---|---|---|---|
| Display/Hero | Syne | 800 | 96px (clamp 56–112) | 0.92 | -0.04em | Hero H1 |
| Display/H2 | Syne | 800 | 64px (clamp 35–64) | 0.95 | -0.03em | Section headings |
| Display/H3 | Syne | 700 | 18px–30px | 1.1 | -0.025em | Project titles |
| Display/Card Title | Syne | 700 | 17.6px | auto | 0 | Discipline cards, step titles |
| Display/Stat | Syne | 800 | 44.8px | 1 | 0 | Hero stat numbers |
| Display/Button | Syne | 700 | 14.4px | auto | 0.05em | Buttons, nav CTA |
| Display/Label | Syne | 700 | 12.8px | auto | 0.08em | View all link |
| Body/Default | Space Grotesk | 400 | 16.8px | 1.8 | 0 | Paragraphs |
| Body/Sub | Space Grotesk | 400 | 16.8px | 1.7 | 0 | Hero subtitle |
| Body/Small | Space Grotesk | 500 | 13.6px | auto | 0.08em | Nav links |
| Body/XSmall | Space Grotesk | 600 | 12.5px | auto | 0.16em | Section labels, tag uppercase |
| Body/Micro | Space Grotesk | 500 | 12.8px | auto | 0.1em | pc-year, pc-cat |

### Effects
| Name | Value |
|---|---|
| Card hover shadow | `0 8px 40px rgba(26,72,160,0.1)` |
| Red button shadow | `0 16px 40px rgba(241,6,11,0.3)` |
| Testimonial hover | `0 8px 32px rgba(26,72,160,0.08)` |
| Nav blur | `backdrop-filter: blur(16px)` |

### Spacing Scale
Use multiples of 8px. Key values: 8, 14, 16, 20, 24, 28, 32, 40, 48, 60, 80, 100, 120, 140px

---

## 2. Page Structure

All sections are full-width. Max content width: **1320px**, centered with `margin: 0 auto`.
Horizontal padding: **40px** on each side.

```
┌─────────────────────────────────────────┐
│ NAV (fixed, full-width)                 │
├─────────────────────────────────────────┤
│ HERO (100vh, 2-col grid)                │
├─────────────────────────────────────────┤
│ MARQUEE (yellow strip)                  │
├─────────────────────────────────────────┤
│ ABOUT (bg: #F5F4EF)                     │
├─────────────────────────────────────────┤
│ WORK (bg: #ECEAE4)                      │
├─────────────────────────────────────────┤
│ PROCESS (bg: #F5F4EF)                   │
├─────────────────────────────────────────┤
│ SKILLS (bg: #ECEAE4)                    │
├─────────────────────────────────────────┤
│ TESTIMONIALS (bg: #F5F4EF)              │
├─────────────────────────────────────────┤
│ CONTACT (bg: #ECEAE4)                   │
├─────────────────────────────────────────┤
│ FOOTER                                  │
└─────────────────────────────────────────┘
```

---

## 3. Components

### 3.1 Button / Primary (`.btn-primary`)
- Background: `#FFEE15`
- Text: `#F5F4EF` (on `#0D0D0D` body)
- Font: Syne 700, 14.4px, uppercase, letter-spacing 0.05em
- Padding: 16px top/bottom, 32px left/right
- Clip-path chamfer: top-right and bottom-left corners cut at 14px
- Hover: bg `#F1060B`, text `#F5F4EF`

### 3.2 Button / Outline (`.btn-outline`)
- Background: transparent
- Border: 2px solid `rgba(0,0,0,0.2)`
- Text: `#0D0D0D`
- Font: Syne 700, 14.4px, uppercase, letter-spacing 0.05em
- Padding: 14px top/bottom, 30px left/right
- Hover: border `#FFEE15`, text `#FFEE15`

### 3.3 Nav CTA (`.nav-cta`)
- Background: `#FFEE15`
- Text: `#F5F4EF`
- Font: Syne 700, 13.6px, uppercase, letter-spacing 0.06em
- Padding: 10px top/bottom, 22px left/right
- No border-radius (sharp corners)
- Hover: bg `#F1060B`, text `#F5F4EF`

### 3.4 Tag / Pill (`.tag`)
- Padding: 7px top/bottom, 16px left/right
- Border: 1px solid `rgba(0,0,0,0.15)`
- Font: Space Grotesk 500, 12.8px, uppercase, letter-spacing 0.06em
- Variant `.tag.blue`: bg `#1A48A0`, border `#1A48A0`, text `#F5F4EF`
- Variant `.tag.yellow`: bg `#FFEE15`, border `#FFEE15`, text `#F5F4EF`

### 3.5 Section Label (`.section-label`, `.about-label`)
- Font: Space Grotesk 600, 12.5px, uppercase, letter-spacing 0.16em
- Color: `#1A48A0`
- Margin-bottom: 20px (about) or 14px (section)

### 3.6 Section Title Stroke variant
- Applies to `<em>` inside `.section-title` and `.about-title`
- Text stroke: 2px solid `rgba(13,13,13,0.35)`, fill: transparent
- Creates outlined/hollow text effect

---

## 4. Section Specs

---

### 4.1 NAV
**Frame:** 1440 × 64px (auto-height), fixed position
**Layout:** Flex row, space-between, align-center
**Padding:** 20px top/bottom, 40px left/right
**Background (scrolled):** `rgba(245,244,239,0.92)` + blur(16px)
**Border-bottom (scrolled):** `0 1px 0 rgba(0,0,0,0.08)`

**Left — Logo "AV."**
- Font: Syne 800, 17.6px, letter-spacing -0.02em
- "." colored `#FFEE15`

**Center — Nav Links**
- Items: Work · About · Process · Skills
- Font: Space Grotesk 500, 13.6px, uppercase, letter-spacing 0.08em
- Color: `#666666`
- Gap between items: 36px
- Hover: color `#1A48A0` + 2px underline `#1A48A0` slides in from left

**Right — CTA Button**
- Text: "Let's Talk" → see Button/Nav CTA component

---

### 4.2 HERO
**Frame:** 1440 × 100vh (min 900px)
**Background:** `#F5F4EF`
**Padding:** 120px top, 40px left/right, 60px bottom
**Grid:** 2 columns (1fr 1fr), gap 40px
**Rows:** content row + stats row

#### Hero / Left Column
**Tag badge** (above headline)
- Height: ~30px
- Background: `rgba(26,72,160,0.08)`
- Border: 1px solid `rgba(26,72,160,0.25)`
- Color: `#1A48A0`
- Font: Space Grotesk 600, 12.5px, uppercase, letter-spacing 0.12em
- Padding: 6px 14px
- Has a 6×6px filled blue circle dot on the left
- Text: "Product Designer · Creative Strategist"
- Margin-bottom: 28px

**Hero Headline** (H1)
- Font: Syne 800
- Size: 96px (desktop, ~7vw clamped)
- Line height: 0.92
- Letter spacing: -0.04em
- 4 lines:
  - Line 1: "Design" — color `#0D0D0D`
  - Line 2: "That" — text-stroke 2px `rgba(13,13,13,0.4)`, fill transparent (hollow)
  - Line 3: "Moves" — color `#1A48A0`
  - Line 4: "Business" — color `#F1060B`

**Subtitle paragraph**
- Font: Space Grotesk 400, 16.8px, line-height 1.7
- Color: `rgba(13,13,13,0.6)`
- Max-width: 400px
- Margin-top: 28px
- Text: "I craft products at the intersection of business impact, human behavior, and bold visual craft — turning complex problems into experiences people actually want to use."

**CTA Buttons row** (margin-top: 40px, gap: 16px)
- Button 1: Primary "See My Work" → see 3.1
- Button 2: Outline "Work Together" → see 3.2

**Background decorations (in frame, behind content)**
- Circle 1: 520×520px, fill `#1A48A0`, opacity 10%, blur(80px), position top-right offset (-80px, 80px)
- Circle 2: 300×300px, fill `#F1060B`, opacity 12%, blur(80px), position bottom-center

#### Hero / Right Column
**Image Frame container** (max-width 460px, aligned right)
- Inner image block: full-width, aspect-ratio 4:5
- Background: linear gradient 135° from `#1A48A0` to `#0d2b6e`
- Contains repeating diagonal lines pattern (45°, opacity 5%, color `#FFEE15`, 1px every 21px)
- Placeholder text "AV" centered: Syne 800, ~128px, color `rgba(255,238,21,0.2)`

**Frame accents:**
- Top-right offset frame: same size as image, border 2px solid `#FFEE15`, offset +16px top, +16px right
- Bottom-left square: 80×80px, fill `#F1060B`, offset -24px bottom, -24px left

#### Hero / Stats Bar (full-width, below grid)
**Layout:** Flex row, 4 equal items
**Border-top:** 1px solid `rgba(0,0,0,0.1)`
**Padding-top:** 40px, margin-top: 20px
**Dividers:** 1px solid `rgba(0,0,0,0.1)` between items

| Stat | Number | Label |
|---|---|---|
| Projects Shipped | **47+** | "Projects Shipped" |
| Industries Served | **12+** | "Industries Served" |
| Revenue Influenced | **$2.4M+** | "Revenue Influenced" |
| Years Experience | **5+** | "Years Experience" |

**Stat number style:** Syne 800, 44.8px, line-height 1, color `#1A48A0`
**Stat label style:** Space Grotesk, 12.8px, uppercase, letter-spacing 0.1em, color `#666666`, margin-top 6px

---

### 4.3 MARQUEE
**Frame:** 1440 × ~50px
**Background:** `#FFEE15`
**Padding:** 14px top/bottom

**Scrolling items** (infinite loop, duplicated):
Product Strategy · UX Research · Visual Design · Business Impact · Design Systems · Prototyping · Brand Identity · Art Direction

**Item style:**
- Font: Syne 700, 14.4px, uppercase, letter-spacing 0.08em
- Color: `#F5F4EF`
- Padding: 0 32px
- Separator dot: 8×8px circle, fill `#F1060B`

*In Figma: draw all 16 items in a horizontal frame, mask with overflow hidden, add auto-layout row.*

---

### 4.4 ABOUT
**Frame:** 1440px wide
**Background:** `#F5F4EF`
**Padding:** 140px top/bottom, 40px left/right
**Inner grid:** max-width 1320px, 2 columns (1.2fr 1fr), gap 80px, align-items start

#### About / Left Column
- Label: "About Me" → Section Label component
- H2: "More Than / **Pretty** / Pixels" (3 lines)
  - "Pretty" is hollow/stroke style (see stroke variant)
  - Size: 72px (clamp 38–72), Syne 800, line-height 0.95, letter-spacing -0.03em
  - Margin-bottom: 32px
- Body paragraph 1 (margin-bottom 24px):
  *"I'm **Ava Voss** — a product designer who operates at the intersection of business strategy, user psychology, and craft..."*
- Body paragraph 2:
  *"With a background spanning fintech, e-commerce, SaaS, and consumer apps..."*
- Tags row (margin-top 32px, flex-wrap, gap 10px):
  - "Product Thinking" — `.tag.blue`
  - "Art Direction" — `.tag.yellow`
  - "Growth Design" — `.tag`
  - "Systems Design" — `.tag`
  - "Research & Strategy" — `.tag`
  - "Motion Design" — `.tag`

#### About / Right Column (padding-top 60px, flex column, gap 24px)
**Discipline Card** (×4)
- Background: `#FFFFFF`
- Border: 1px solid `rgba(0,0,0,0.1)`
- Padding: 28px
- Left accent bar: 4px wide, full height, color `#FFEE15`, slides in on hover
- Hover: border `rgba(26,72,160,0.3)`, translate right 6px

| Card | Icon | Title | Description |
|---|---|---|---|
| 1 | 📊 | Business Strategy | "I connect design decisions to KPIs, revenue, and retention..." |
| 2 | 🎨 | Artistic Vision | "Strong editorial sensibility — from bold typography to editorial layouts..." |
| 3 | 🔬 | Technical Fluency | "I speak developer. I prototype in code, understand APIs..." |
| 4 | 🧭 | Product Strategy | "From 0→1 to 1→N, I help teams prioritize, define, and roadmap..." |

Card title: Syne 700, 17.6px
Card desc: Space Grotesk 400, 14px, color `#666666`, line-height 1.6

---

### 4.5 WORK
**Frame:** 1440px wide
**Background:** `#ECEAE4`
**Padding:** 120px top/bottom, 40px left/right

**Section header** (max-width 1320px, flex row, space-between, align flex-end)
- Left: Label "Selected Work" + H2 "Work That / *Actually* Shipped"
- Right: Link "More Projects →" (Syne 700, 14.4px, uppercase, color `#1A48A0`)

**Projects Grid** (max-width 1320px, 12-column grid, gap 24px)

| Card | Columns | Thumb ratio |
|---|---|---|
| Card 1 (FluxPay) | col 1–7 (7/12) | 16:10 |
| Card 2 (Nōke) | col 8–12 (5/12) | 4:5 |
| Card 3 (Stratum) | col 1–4 (4/12) | 4:5 |
| Card 4 (Alloc) | col 5–12 (8/12) | 16:10 |

**Project Card component:**
- Background: `#FFFFFF`
- Border: 1px solid `rgba(0,0,0,0.1)`
- No border-radius

**Thumbnail area:**
- Full-width, ratio as above
- Placeholder gradient backgrounds:
  - Blue-bg: `#c5d8f5` → `#a8c4f0` → `#8ab0eb` (FluxPay "FX", Alloc "AL")
  - Red-bg: `#fde8e8` → `#f9c5c5` (Nōke "NK")
  - Yellow-bg: `#fff9cc` → `#fff0a0` (Stratum "DS")
- Initials text: Syne 800, 80px, color at 12–15% opacity
- Hover overlay: `rgba(26,72,160,0.7)` + center arrow `→` in 64×64px yellow square

**Card body** (padding 28px left/right, 28px top, 32px bottom):
- Meta row: year (gray, 12px, uppercase) + category badge (blue bg 8%, border blue 20%, blue text, 11.5px, uppercase, padding 3px 10px)
- Title: Syne 800, ~22–30px (clamp), line-height 1.1, letter-spacing -0.025em, margin-bottom 10px
- Description: Space Grotesk 400, 14px, color `#666666`, line-height 1.65, margin-bottom 24px
- Metrics row (border-top 1px `rgba(0,0,0,0.08)`, padding-top 20px, flex row, gap 20px):
  - Each metric: value (Syne 800, 24px) + label (12px, uppercase, gray, letter-spacing 0.06em)

**Project Data:**

**Card 1 — FluxPay**
- Year: 2024 | Category: Fintech · Mobile
- Title: "FluxPay — Redesigning the Money Movement Experience"
- Metrics: +68% Activation (green `#15803d`), −42% Drop-off (blue `#1A48A0`), 4.8★ App Store (blue `#1d4ed8`), $1.2M Revenue (red)

**Card 2 — Nōke**
- Year: 2024 | Category: E-commerce · Brand
- Title: "Nōke — DTC Brand Identity & Storefront"
- Metrics: +91% Conversion (green), 3.2× ROAS (blue)

**Card 3 — Stratum**
- Year: 2023 | Category: Design System · SaaS
- Title: "Stratum Design System"
- Metrics: −60% Design Handoff Time (green), 4× Dev Velocity (blue)

**Card 4 — Alloc**
- Year: 2023 | Category: SaaS · B2B · Dashboard
- Title: "Alloc — Operations Intelligence Platform for Logistics"
- Metrics: −54% Time-on-Task (green), +38% User Satisfaction (blue), $800K Annual Ops Savings (blue), 98% Renewal Rate (red)

---

### 4.6 PROCESS
**Frame:** 1440px wide
**Background:** `#F5F4EF`
**Padding:** 140px top/bottom, 40px left/right
**Watermark text:** "PROCESS" in background — Syne 800, ~224px, color `rgba(0,0,0,0.04)`, centered horizontally

**Section header:** Label "How I Work" + H2 "From *Ambiguous* / to Inevitable"

**Steps Grid** (4 columns, equal width, margin-top 80px)
**Connector line:** 1px horizontal line top: 36px, left: 12.5%, right: 12.5%
Gradient: `#FFEE15` → `#1A48A0` → `#F1060B` → `#FFEE15`

**Each step** (text-align center, padding 0 24px):
- Circle number: 72×72px, border 2px solid `#1A48A0`, fill `#F5F4EF`, centered
  - Number: Syne 800, 20.8px, color `#1A48A0`
  - Margin-bottom: 28px
  - Hover: fill `#FFEE15`, text `#F5F4EF`, scale 1.1×
- Title: Syne 700, 18.4px, margin-bottom 12px
- Description: Space Grotesk, 13.6px, color `#666666`, line-height 1.7

| Step | Number | Title | Description |
|---|---|---|---|
| 1 | 01 | Discover & Frame | "Stakeholder interviews, user research, competitive analysis. I find the real problem — not the assumed one." |
| 2 | 02 | Strategize & Hypothesize | "Jobs-to-be-done mapping, opportunity sizing, success metrics. Design direction tied to business outcomes." |
| 3 | 03 | Design & Prototype | "Bold, editorial concepts rapidly validated. High-fidelity prototypes that feel real enough to test." |
| 4 | 04 | Ship & Measure | "Close collaboration with engineering, post-launch monitoring, iteration loops tied to product KPIs." |

---

### 4.7 SKILLS
**Frame:** 1440px wide
**Background:** `#ECEAE4`
**Padding:** 120px top/bottom, 40px left/right

**Header:** Label "Capabilities" + H2 "The Full / *Stack* Designer"

**Skills Grid** (max-width 1320px, 3 columns, gap 2px, margin-top 80px)

**Skill Block component** (padding 48px 40px):
- Default bg: `#F8F7F2`, border 1px `rgba(0,0,0,0.08)`
- Bottom accent bar: 3px height, scaleX 0→1 on hover from left
- Hover bg: `#EEECD7`

**Variants:**
- `.b` (Blue): bg `#1A48A0`, accent bar `#FFEE15`, title color `#FFEE15`, hover bg `#1e53b8`
- `.y` (Yellow): bg `rgba(255,238,21,0.35)`, hover bg `rgba(255,238,21,0.6)`, accent bar `#FFEE15`
- Default: accent bar `#1A48A0`

**Block icon:** 32px emoji, margin-bottom 16px
**Block title:** Syne 700, 20px, margin-bottom 14px
**Block list items:** Space Grotesk 400, 14px, color `rgba(13,13,13,0.62)`, line-height auto
- Each item has "—" prefix in `#1A48A0`, 12px
- Blue block list items: color `rgba(255,255,255,0.75)`

| Block | Variant | Icon | Title | Items |
|---|---|---|---|---|
| 1 | Blue | 🎯 | Product Design | End-to-end product design, Information architecture, Interaction design, Usability testing, Design sprints |
| 2 | Default | 🔭 | UX Research | User interviews & surveys, Jobs-to-be-done framework, Heuristic evaluation, A/B testing strategy, Analytics & insight synthesis |
| 3 | Yellow | 📐 | Visual & Brand | Brand identity systems, Editorial & print design, Motion & micro-interactions, Art direction, Illustration & iconography |
| 4 | Default | 🛠️ | Tools & Tech | Figma · Framer · Webflow, HTML / CSS / JS basics, Lottie & Rive animation, Jira · Linear · Notion, Maze · FullStory · Hotjar |
| 5 | Default | 📈 | Growth & Strategy | Growth design & funnels, Conversion rate optimization, Retention & engagement, Pricing page design, PLG onboarding flows |
| 6 | Default | 🌐 | Design Leadership | Design system governance, Cross-functional facilitation, Design critique & mentorship, Roadmap & scoping, Stakeholder alignment |

---

### 4.8 TESTIMONIALS
**Frame:** 1440px wide
**Background:** `#F5F4EF`
**Padding:** 120px top/bottom, 40px left/right

**Header:** Label "What People Say" + H2 "Real Words, / *Real* Results"

**Testimonials Grid** (max-width 1320px, 2 columns: 1.6fr 1fr, gap 24px, margin-top 64px)

**Testimonial Card component:**
- Background: `#FFFFFF`
- Border: 1px solid `rgba(0,0,0,0.1)`
- Padding: 48px
- Quote mark: Syne 800, 80px, color `#1A48A0`, opacity 20%, position absolute top-left (24px, 40px)
- Text: Space Grotesk 400, 17.6px, line-height 1.75, color `rgba(13,13,13,0.78)`, margin-bottom 32px, padding-top 24px
- Author row: flex, gap 14px, align-center
  - Avatar: 48×48px circle, gradient `#1A48A0` → `#FFEE15`, initials Syne 800 color `#F5F4EF`
  - Name: Syne 700, 15.2px
  - Role: Space Grotesk 400, 12.8px, color `#666666`, margin-top 2px

**Featured card** (`.featured`) — Left column, full height:
- Background: `#1A48A0`
- Text: `#F5F4EF`, size 19.2px
- Quote mark color: `#FFEE15`, opacity 60%
- Author name color: `#F5F4EF`
- Author role color: `rgba(245,244,239,0.65)`

**Testimonial Data:**

**Featured (left):**
- Quote: "Ava doesn't just deliver beautiful designs — she completely reframes how you think about the problem..."
- Author: Jonas Keller, initials "JK", CPO, FluxPay · Series B Fintech

**Right column — 2 stacked cards** (flex column, gap 24px):

Card 2:
- Quote: "The design system Ava built is hands down the best investment we made last year..."
- Author: Sofia Reinholt, initials "SR", VP Engineering, Alloc

Card 3:
- Quote: "Working with Ava felt like hiring a creative director, strategist, and designer all in one..."
- Author: Mia Castillo, initials "MC", Founder, Nōke Skincare

---

### 4.9 CONTACT
**Frame:** 1440px wide
**Background:** `#ECEAE4`
**Padding:** 120px top, 80px bottom, 40px left/right
**Background decoration:** Radial gradient circle top-right, 600×600px, `rgba(26,72,160,0.25)` → transparent, offset -200px -200px

**Inner grid** (max-width 1320px, 2 columns 1fr 1fr, gap 100px, align-center)

#### Contact / Left
- Label: "Let's Work Together"
- H2 (6rem/96px, line-height 0.92, letter-spacing -0.04em):
  - Line 1: "Got a" — fill `#0D0D0D`
  - Line 2: "Bold" — stroke 2px `#F1060B`, fill transparent (hollow red outline)
  - Line 3: "Idea?" — fill `#0D0D0D`
- Subtitle: Space Grotesk 400, 16px, color `rgba(13,13,13,0.6)`, line-height 1.8, max-width 380px, margin-bottom 40px
- Contact links (flex column, gap 14px):
  - Each link: flex row, gap 14px, align-center
  - Icon box: 40×40px, border 1px `rgba(0,0,0,0.15)`, centered
  - Text: Space Grotesk 400, 14.4px, color `rgba(13,13,13,0.7)`
  - Hover: icon box fill `#1A48A0`, text color `#1A48A0`
  - Links: ✉ ava@avadoes.work · in linkedin.com/in/avavoss · Bh behance.net/avavoss

#### Contact / Right — Contact Form
**Form** (flex column, gap 20px):

- Row 1 (2-col grid, gap 20px):
  - Input "Name" (placeholder: "Your name")
  - Input "Email" (placeholder: "your@email.com")
- Select "Project Type" (options: Product Design (0→1), UX Redesign, Brand Identity, Design System, Strategy & Audit, Other)
- Textarea "Tell me about the project" (height 120px, placeholder text)
- Submit button "Send Message →"
  - Full width
  - Background `#FFEE15`, text `#F5F4EF`
  - Font: Syne 800, 15.2px, uppercase, letter-spacing 0.06em
  - Padding: 18px top/bottom, 40px left/right
  - Clip-path chamfer 16px top-right and bottom-left

**Form field style:**
- Background: `#FFFFFF`
- Border: 1px solid `rgba(0,0,0,0.15)`
- Font: Space Grotesk 400, 15.2px
- Padding: 14px 18px
- Focus border: `#1A48A0`
- Label: Space Grotesk 600, 12.5px, uppercase, letter-spacing 0.1em, color `#666666`

---

### 4.10 FOOTER
**Frame:** 1440 × auto
**Padding:** 32px top/bottom, 40px left/right
**Border-top:** 1px solid `rgba(0,0,0,0.1)`
**Layout:** Flex row, space-between, align-center, flex-wrap, gap 16px

- **Left:** "© 2026 Ava Voss. Designed & built with intention." — Space Grotesk 400, 12.8px, color `#666666`
- **Center:** 4 social icon links (𝕏, in, Bh, Dr)
  - Each: 36×36px, border 1px `rgba(0,0,0,0.15)`, text color `#666666`, font 12.8px
  - Hover: bg `#FFEE15`, text `#F5F4EF`, border `#FFEE15`
  - Gap: 16px
- **Right:** "Back to top ↑" — Syne 700, 12.8px, uppercase, letter-spacing 0.1em, color `#666666`
  - Hover: color `#1A48A0`

---

## 5. Figma Layer Naming Convention

```
Page: Portfolio — Desktop
  Frame: 01_Nav
  Frame: 02_Hero
    Group: Hero/Left
      Component: Hero/Tag
      Text: Hero/Headline
      Text: Hero/Subtitle
      Group: Hero/CTAs
    Group: Hero/Right
      Component: Hero/ImageFrame
    Group: Hero/StatsBar
      Component: Stat/ProjectsShipped
      Component: Stat/Industries
      Component: Stat/Revenue
      Component: Stat/YearsExp
  Frame: 03_Marquee
  Frame: 04_About
    Group: About/Left
    Group: About/Right
      Component: DisciplineCard (×4)
  Frame: 05_Work
    Group: Work/Header
    Group: Work/ProjectsGrid
      Component: ProjectCard/FluxPay
      Component: ProjectCard/Noke
      Component: ProjectCard/Stratum
      Component: ProjectCard/Alloc
  Frame: 06_Process
    Group: Process/Header
    Group: Process/Steps
      Component: ProcessStep (×4)
  Frame: 07_Skills
    Group: Skills/Header
    Group: Skills/Grid
      Component: SkillBlock/Blue (×1)
      Component: SkillBlock/Default (×4)
      Component: SkillBlock/Yellow (×1)
  Frame: 08_Testimonials
    Group: Testimonials/Header
    Group: Testimonials/Grid
      Component: TestimonialCard/Featured
      Component: TestimonialCard/Default (×2)
  Frame: 09_Contact
    Group: Contact/Left
    Group: Contact/Form
  Frame: 10_Footer
```

---

## 6. Figma Setup Steps

1. **Create color styles** for all 9 colors in §1
2. **Create text styles** for all 12 type scales in §1
3. **Create effect styles** for 4 shadow/blur values
4. **Build components** in order: Button/Primary, Button/Outline, Tag, SectionLabel, DisciplineCard, ProjectCard, SkillBlock, TestimonialCard, ProcessStep, StatItem
5. **Build frames** section by section top to bottom
6. Use **Auto Layout** everywhere possible (nav, buttons, cards, grids via frame+layout grid)
7. Add **1320px max-width constraint** to inner content groups (use Frame with fixed width centered)
