---
name: site-conventions
description: >-
  Encodes the First Call Fencing design system: Tailwind v4 tokens, typography
  patterns, spacing conventions, component templates, and hard rules. Use when
  building a new page section, UI component, or layout element for
  firstcallfencing.com — ensures output matches the existing site's visual
  conventions exactly.
---

# FCF Site Style Guide

## Design Token Reference

Defined in `src/app/globals.css` via `@theme`. Use Tailwind utility names (e.g. `text-orange`, `bg-dark`) or inline `style={{}}` for values not covered by a utility.

**`tailwind.config.ts` is stale** — ignore its color and font values. `@theme` in `globals.css` overrides them at runtime.

### Colors

| Token | Hex | Use |
|---|---|---|
| `--color-orange` | `#FD8002` | CTAs, accents, eyebrow text, checkmarks, phone numbers |
| `--color-dark` / `--color-ink` | `#231f1b` | Dark section bg, primary text on light |
| `--color-gray` | `#6b6157` | Body text on white/warm backgrounds |
| `--color-rule` | `#e3ddd3` | Card borders, dividers on light sections |
| `--color-warm` | `#f6f3ee` | Alternate light section background |
| `--color-footer` | `#171411` | Footer background |
| `--color-hairline-dark` | `#443e37` | Borders on dark bands |
| `--color-muted-dark` | `#b5aea4` | Secondary text on dark bands |

Additional raw values used in the codebase (no token alias):
- `#ff8a4d` — slightly lighter orange, used on dark backgrounds for orange text/links
- `#2e2a25` — hairline border in footer/very-dark sections
- `#d8d2c9` — body copy on dark bands (lighter than `--color-muted-dark`)
- `#cfc9c0` — utility bar text
- `#f0ede6` — column headers in footer

### Fonts

| CSS variable | Font | Tailwind class | Use |
|---|---|---|---|
| `--font-condensed` | Archivo 800/900 | `font-condensed` | All headings, eyebrows, phone numbers, buttons |
| `--font-sans` | Work Sans 400–600 | (default body font) | All body copy, labels, nav |

---

## Hard Rules

- **No rounded corners anywhere.** No `rounded-*` on cards, buttons, inputs, or images.
- **Orange is an accent, never a large fill.** Never use `bg-orange` for a full section background.
- **No decorative gradients.** The only allowed gradient is the hero's left-edge scrim for text legibility.
- **No box shadows on cards.** Light-section cards use `1px solid #e3ddd3` borders only. Shadows are allowed on cards that sit on dark backgrounds.
- **`md:` breakpoint only.** The site uses a single breakpoint. Never add `sm:`, `lg:`, `xl:`, or `2xl:` classes.
- **Inline `style={{}}` for precision colors.** When a color value isn't covered by a Tailwind token (e.g. `#d8d2c9`, `#2e2a25`), use an inline style rather than inventing a new utility.
- **Never add unlayered `* { padding: 0; margin: 0; }` to `globals.css`.** CSS outside `@layer` overrides all utility classes.

---

## Typography Patterns

### Headings (Archivo)
```tsx
// Major section headline
<h2
  className="font-condensed font-black tracking-tight text-ink"
  style={{ fontSize: "clamp(26px, 3vw, 34px)", letterSpacing: "-0.01em" }}
>

// Hero headline (larger clamp)
<h1
  className="font-condensed font-black leading-[1.04] tracking-tight"
  style={{ fontSize: "clamp(32px, 3.8vw, 50px)", color: "#ffffff" }}
>

// Card or sub-heading (fixed size)
<h3 className="font-condensed font-black text-[18px] text-ink mb-2">
```

### Eyebrow Labels
Always `font-bold uppercase` + orange + explicit letter-spacing. Used above every major heading.
```tsx
<p className="text-[12.5px] font-bold uppercase tracking-[0.16em] text-orange mb-2">
  Services
</p>
```

Wider tracking variant (used in hero, card headers):
```tsx
<p className="text-[15px] font-bold uppercase tracking-[5px] text-orange mb-7">
```

### Body Copy
```tsx
// Standard body paragraph
<p className="text-[15px] leading-[1.65]" style={{ color: "#6b6157" }}>

// Body on dark background
<p className="text-[17px] leading-[1.65]" style={{ color: "#d8d2c9", maxWidth: "48ch" }}>

// Small body / card text
<p className="text-[14px] leading-[1.6]" style={{ color: "#6b6157" }}>
```

### Phone Numbers
Always Archivo black + orange. Used in Masthead and Footer.
```tsx
<a className="font-condensed font-black text-[21px] text-orange leading-tight hover:opacity-80 transition-opacity">
```

### Navigation Links
```tsx
<a
  className="text-[14.5px] font-semibold hover:text-orange transition-colors"
  style={{ color: "#443e37" }}
>
```

### CTA Button
```tsx
<a className="block w-full text-center text-white py-[15px] font-condensed font-black text-[17px] uppercase tracking-[0.04em] bg-orange hover:bg-[#cf4f0a] transition-colors">
  Get My Easy Quote →
</a>
```

---

## Layout & Spacing

### Section Container
Full-width block; each section owns its own background. No max-width wrapper.
```tsx
// Light section
<section className="px-8 py-[56px] md:px-[44px] bg-white">

// Dark band
<section className="px-8 py-[56px] md:px-[44px]" style={{ background: "#231f1b" }}>

// Footer-dark band
<section className="px-8 md:px-[44px] pt-[44px] pb-[26px]" style={{ background: "#171411" }}>
```

### Responsive Grid
```tsx
// 3-column card grid
<div className="grid grid-cols-1 md:grid-cols-3 gap-[22px]">

// 2-column asymmetric (content + sidebar)
<div className="grid md:grid-cols-[1fr_480px]">

// 4-column footer
<div className="grid grid-cols-1 md:grid-cols-[2fr_1fr_1fr_1.4fr] gap-10">
```

### Standard Spacing Values
- Horizontal padding: `px-8` mobile → `px-[44px]` desktop
- Section vertical padding: `py-[56px]` standard, `py-[72px]` hero
- Card internal padding: `padding: "18px 20px 20px"` (inline)
- Heading bottom margin: `mb-7` after eyebrow+heading group

---

## Component Templates

### Light Section with Eyebrow + Heading
```tsx
<section className="px-8 py-[56px] md:px-[44px] bg-white">
  <p className="text-[12.5px] font-bold uppercase tracking-[0.16em] text-orange mb-2">
    Section Label
  </p>
  <h2
    className="font-condensed font-black tracking-tight text-ink mb-7"
    style={{ fontSize: "clamp(26px, 3vw, 34px)", letterSpacing: "-0.01em" }}
  >
    Section Heading
  </h2>
  {/* content */}
</section>
```

### Dark Band Section
```tsx
<section
  className="px-8 py-[56px] md:px-[44px]"
  style={{ background: "#231f1b" }}
>
  <p className="text-[12.5px] font-bold uppercase tracking-[0.16em] text-orange mb-2">
    Section Label
  </p>
  <h2
    className="font-condensed font-black tracking-tight mb-7"
    style={{ fontSize: "clamp(26px, 3vw, 34px)", color: "#ffffff" }}
  >
    Section Heading
  </h2>
  <p className="text-[15px] leading-[1.65]" style={{ color: "#d8d2c9" }}>
    Body copy.
  </p>
</section>
```

### Standard Card (light section)
```tsx
<div style={{ border: "1px solid #e3ddd3" }}>
  <div className="relative overflow-hidden" style={{ height: 200 }}>
    <Image src="/product-fencing.jpg" alt="..." fill className="object-cover" sizes="(max-width: 768px) 100vw, 33vw" />
  </div>
  <div style={{ padding: "18px 20px 20px" }}>
    <h3 className="font-condensed font-black text-[18px] text-ink mb-2">Card Title</h3>
    <p className="text-[14px] leading-[1.6]" style={{ color: "#6b6157" }}>Card body copy.</p>
  </div>
</div>
```

### Featured Card (dark bg, accent top border)
```tsx
<div
  style={{
    background: "#1a1714",
    border: "1px solid #2e2a25",
    borderTop: "3px solid #FD8002",
    boxShadow: "0 18px 44px rgba(0,0,0,0.4)",
  }}
>
  <div style={{ padding: "24px 28px 28px" }}>
    <p className="text-[15px] font-bold uppercase tracking-[3px] text-orange mb-1">
      Eyebrow
    </p>
    <h3
      className="font-condensed font-black uppercase tracking-[2px] mb-4"
      style={{ fontSize: "22px", color: "#ffffff" }}
    >
      Card Heading
    </h3>
    {/* content */}
    <a className="block w-full text-center text-white py-[15px] font-condensed font-black text-[17px] uppercase tracking-[0.04em] bg-orange hover:bg-[#cf4f0a] transition-colors mt-6">
      Call to Action →
    </a>
  </div>
</div>
```

### Trust / Checklist Points
```tsx
<ul className="flex flex-wrap gap-x-7 gap-y-2 text-[14px] font-semibold">
  {["Point one", "Point two", "Point three"].map((point) => (
    <li key={point} className="flex items-center gap-2">
      <span className="text-[17px]" style={{ color: "#ff8a4d" }}>✓</span>
      <span style={{ color: "#ffffff" }}>{point}</span>
    </li>
  ))}
</ul>
```

---

## Border & Divider Reference

| Context | Style |
|---|---|
| Card on white | `border: "1px solid #e3ddd3"` (inline) |
| Divider between items on white | `borderBottom: "1px solid #e3ddd3"` |
| Masthead bottom rule | `borderBottom: "4px solid #FD8002"` |
| Card/element on dark band | `border: "1px solid #2e2a25"` |
| Footer bottom bar | `borderTop: "1px solid #2e2a25"` |
| Featured card top accent | `borderTop: "3px solid #FD8002"` |

---

## Image Usage

- Raster photos: `<Image>` from `next/image` with `object-cover`
- Logos: `<Image unoptimized>` — both `logo.svg` (light bg) and `logo-dark.svg` (dark bg) require `unoptimized`
- Hero GIF: raw `<img>` tag (not `<Image>`) since Next.js Image doesn't animate GIFs
- Image containers always: `relative overflow-hidden` with an explicit height
