# Fuegos Design System

Fuegos is a German e-commerce shop selling modular forestry tool belts (Forstgürtel) and accessories. The brand stands for precision craftsmanship ("Schwäbische Maßarbeit"), durability, and a professional forestry audience.

## Brand Personality

- **Rugged, precise, professional** — not playful or soft
- **Angular and sharp** — no rounded corners anywhere
- **German quality** — "Made in Germany", functional over decorative
- **Monochromatic core** — black/white with orange accent, red is logo-only

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-black` | `#000000` | Primary CTA buttons, headings, footer background |
| `--color-white` | `#FFFFFF` | Backgrounds, text on dark |
| `--color-orange` | `#E09900` | Accent, badges, star ratings, overlines |
| `--color-red` | `#DA181F` | Logo only — NEVER use for buttons or UI elements |
| `--color-text` | `#444444` | Body text |
| `--color-muted` | `#999999` | Secondary text, breadcrumbs, labels |
| `--color-bg-gray` | `#F2F2F2` | Trust bands, section backgrounds |
| `--color-bg-light` | `#F6F6F6` | Cards, feature sections |
| `--color-border` | `#E2E2E2` | Dividers, input borders |

## Typography

| Token | Value | Usage |
|-------|-------|-------|
| `--font-heading` | Bebas Neue, Regular | All headings, buttons, badges |
| `--font-body` | Work Sans, Regular/Medium/SemiBold | All body text, labels, navigation |
| `--font-fallback` | Helvetica, Arial, sans-serif | Fallback |
| `--size-h1` | 60px desktop / 28px mobile | Product titles, hero headlines |
| `--size-h2` | 40px desktop / 24px mobile | Section headings |
| `--size-body` | 16px | Body text |
| `--size-small` | 12–13px | Labels, captions, breadcrumbs |
| `--letter-spacing-btn` | 2px | Buttons and overlines |

## Spacing

- Section padding: `64px 0` desktop / `24px 0` mobile
- Row padding: `32px 0` desktop / `16px 0` mobile
- Content padding horizontal: `35px` desktop / `16px` mobile
- Max content width: `1440px`

## Shape Rules — NON-NEGOTIABLE

> **All elements use 0px border-radius.** No pill buttons, no rounded cards, no soft UI.
> This applies to: buttons, input fields, image containers, badges, modals, dropdowns, thumbnails.
> When referencing other sites as inspiration, always adapt shapes to 0px radius.

## Buttons

### Primary (CTA)
- Background: `#000000`
- Text: `#FFFFFF`, Bebas Neue, 16px, letter-spacing 2px, uppercase
- Padding: `14px 32px`
- Border-radius: `0px`
- Hover: background `#E02B20` (dark red)

### Secondary (Outlined)
- Background: transparent
- Border: `1px solid #000000`
- Text: `#000000`, Bebas Neue, 14px, uppercase
- Border-radius: `0px`

### Ghost (Footer / dark background)
- Border: `1px solid #FFFFFF`
- Text: `#FFFFFF`
- Border-radius: `0px`
- Used for: legal buttons in footer (Datenschutz, Widerrufsrecht, Impressum)

## Components

### Product Gallery (Mobile)
- Layout: Large main image (~75% width) with vertical thumbnail strip on right (~25%)
- Thumbnails: square, no border-radius, active state has 2px black border
- Navigation: swipe on main image, tap thumbnails

### Product Summary (Mobile — stacking order)
1. Product title (Bebas Neue, 22px)
2. Star rating + review count (orange stars)
3. Trust badges (✓ 4 Jahre Garantie · 🇩🇪 Made in Germany)
4. Price (Bebas Neue, 28px, bold)
5. Tax/shipping note (12px, muted)
6. Size variation (square toggle buttons)
7. Shoulder system variation (square image swatches)
8. Add to Cart button (full width, black, Bebas Neue)

### Add to Cart Button
- Full width on mobile
- Height: 52px
- Background: `#000000`
- Text: "IN DEN WARENKORB", Bebas Neue, 16px, letter-spacing 2px
- Sticky on scroll (mobile)

### Footer
- Background: `#000000`
- Logo: white version
- Sections: Navigation links, Shipping partners, Payment methods
- Shipping logos: DHL, Hermes, DPD — white/monochrome
- Payment logos: PayPal, Klarna, VISA, Mastercard, Apple Pay, Amazon Pay — white/monochrome
- Legal: outlined ghost buttons with icons (not plain links)

### Cookie Banner
- Modal overlay (not bottom bar)
- Title: "Wir respektieren deine Privatsphäre"
- Toggle rows: Notwendig / Komfort / Marketing
- Buttons: [Alle zulassen — black filled] [Auswahl speichern — outlined] [Alle ablehnen — outlined]
- All 0px border-radius

### Trust Band
- Background: `#F2F2F2`
- Height: 36px
- Content: Breadcrumb navigation

## Page Structure — Product Page (Mobile)

```
Header
  ├── Utility bar (black, 40px): search + cart icons
  └── Logo bar (white, 60px): FUEGOS logo centered + hamburger

Trust Band (gray, breadcrumb)

Product Section
  ├── Product title + rating          ← ABOVE gallery
  ├── Product gallery (main + thumb strip right)
  ├── Trust badges
  ├── Price
  ├── Size variation
  ├── Shoulder system variation
  └── Add to Cart (sticky, full width)

Feature badges (3-col: Garantie · Modular · Versand)

CTA Section "Mach es dir selbst!"
  ├── Overline: orange, uppercase
  ├── Heading: Bebas Neue, large
  ├── GIF: configurator animation (left col on desktop)
  └── Button: black, "MEIN SYSTEM FINDEN"

Brand Section "Schwäbische Maßarbeit"
  └── Text only, no image

Footer
  ├── Logo + tagline
  ├── Navigation
  ├── Shipping logos (white)
  ├── Payment logos (white)
  └── Legal buttons (ghost outlined)
```

## Assets

| File | Description |
|------|-------------|
| `assets/logo-dark.png` | Logo with claim, dark (on white) 180×43px |
| `assets/logo-white.png` | Logo with claim, white (on black) 778×184px |
| `assets/configurator.gif` | Animated modular system GIF 500×500px |
| `assets/product/main-product.webp` | Main product photo 800×800px |
| `assets/product/detail-cobra.webp` | Detail: Cobra buckle 800×800px |
| `assets/product/detail-mass.webp` | Detail: Measuring tape holder 800×800px |
| `assets/product/detail-axt.webp` | Detail: With axe 800×800px |
| `assets/product/detail-saege.webp` | Detail: With chainsaw 800×800px |
| `assets/variants/var-forstkoppel.webp` | Variant: Forstkoppel shoulder system 150×150px |
| `assets/variants/var-armadillo-front.webp` | Variant: Armadillo S4+ front 150×150px |
| `assets/variants/var-armadillo-back.webp` | Variant: Armadillo S4+ back 150×150px |
| `assets/logos/` | Payment + shipping logos (SVG, monochrome) |

## Live Site

- URL: https://www.fuegos.eu
- Product page: https://www.fuegos.eu/product/profi-forstguertel-alternative-zum-leder-forstguertel/
- Platform: WordPress + WooCommerce + Divi Theme Builder
- Child theme: DiviCommerce
