# Brand-Inspired Template Patterns

Luis Urrutia's most viral content recreates recognizable brand interfaces as PowerPoint templates. This "unexpected format" approach makes ordinary presentations feel fresh and engaging.

## Template Pattern: Netflix UI

**Why it works**: Instantly recognizable, implies binge-worthy content, dark + dramatic.

**Key Design Elements**:
- Dark background (#141414)
- Red accent (#E50914) for CTAs and highlights
- Card-based horizontal scrolling rows
- Large hero banner at top (60% of slide)
- White text, minimal, clean
- Categories/rows labeled in bold white
- Rounded card corners (4-8px)
- Subtle gradient overlay on hero image (bottom fade to black)

**Layout**:
```
┌──────────────────────────────┐
│ Logo                   Nav   │ ← Top bar
│ ┌──────────────────────────┐ │
│ │    HERO BANNER           │ │ ← 60% height, full bleed image
│ │    Title + Description   │ │
│ │    [▶ Play] [ℹ Info]     │ │
│ └──────────────────────────┘ │
│ Trending Now                 │
│ ┌────┐ ┌────┐ ┌────┐ ┌────┐ │ ← Horizontal card row
│ └────┘ └────┘ └────┘ └────┘ │
│ Continue Watching            │
│ ┌────┐ ┌────┐ ┌────┐ ┌────┐ │
│ └────┘ └────┘ └────┘ └────┘ │
└──────────────────────────────┘
```

## Template Pattern: Spotify

**Why it works**: Music/energy vibe, colorful gradients, modern.

**Key Design Elements**:
- Dark background (#191414)
- Green accent (#1DB954)
- Bold gradient backgrounds on section cards (duotone: green→black, purple→blue)
- Circular images (for profile/album art)
- Clean sans-serif type (Circular/Montserrat)
- Card-based layout with rounded corners (8px)
- Progress bars for data visualization

## Template Pattern: Instagram

**Why it works**: Social/visual, familiar grid, profile layout.

**Key Design Elements**:
- White or very light background
- Instagram gradient accent (purple→pink→orange)
- Circular profile images
- 3-column image grid
- Story circles at top
- Like/comment/share icons as decorative elements
- Clean, minimal typography

## Template Pattern: Google Search

**Why it works**: Clean, authoritative, "look it up" framing for data.

**Key Design Elements**:
- White background
- Google's blue (#4285F4), red (#EA4335), yellow (#FBBC05), green (#34A853)
- Search bar as central element
- Tab navigation (All, Images, Videos, Maps, Travel)
- Clean results list format
- Sans-serif body text (Roboto)

## Template Pattern: Newspaper / Editorial

**Why it works**: Authority, editorial quality, classic sophistication.

**Key Design Elements**:
- Off-white/cream background (#F5F0E8)
- Serif headlines (Playfair Display, Georgia, Times New Roman)
- Multi-column layouts (2-3 columns)
- Pull quotes in larger italic text
- Thin black divider lines between sections
- Drop caps on first paragraph
- Dateline and byline formatting

## Template Pattern: Video Game

**Why it works**: Engaging for younger audiences, interactive feel, high energy.

**Key Design Elements**:
- Dark background with neon accents
- Pixel fonts or bold display fonts
- Health bar / XP bar for progress
- Achievement badges for milestones
- Score counters for data
- 8-bit or modern game UI frame
- Glowing effects (box-shadow with color)

## Template Pattern: Book / Novel

**Why it works**: Storytelling feel, immersive, page-turning.

**Key Design Elements**:
- Paper-like background texture
- Serif fonts for body (Garamond, Baskerville)
- Page curl effects on transitions
- Chapter numbering
- Decorative borders/ornaments
- Warm, muted color palette
- Page-flip animation between slides

## How to Adapt Brand Patterns for HTML

1. **Extract the color palette** — use exact brand hex codes
2. **Match typography** — find free Google Font equivalents
3. **Recreate the layout grid** — use CSS Grid or Flexbox
4. **Add signature interactions** — hover effects that match the brand (Netflix card scale, Spotify progress bars)
5. **Keep it recognizable but not a copy** — use the visual language without exact logos/trademarks
6. **Adapt content structure** — Netflix rows = content categories, Spotify playlists = topic groupings

## General Template Quality Checklist

- [ ] Consistent spacing throughout (use a spacing scale)
- [ ] No more than 3 fonts total
- [ ] No more than 3 colors + black/white
- [ ] Every slide follows one of the core layout patterns
- [ ] Transitions are consistent (same type throughout)
- [ ] Images are high quality and properly cropped
- [ ] Text is readable (contrast ratio > 4.5:1)
- [ ] Animation serves purpose (not decorative)
- [ ] Content hierarchy is clear on every slide
- [ ] Presentation has a visual "theme" that carries throughout
