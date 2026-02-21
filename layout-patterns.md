# Slide Layout Patterns

## Core Layouts (Urrutia's Most-Used Patterns)

### 1. Hero Image + Overlay Text
The most common Urrutia layout. Full-bleed image with text overlaid.

```
┌──────────────────────────────┐
│                              │
│   ████████████████████████   │  ← Dark gradient overlay (50-70%)
│   ██ HERO HEADLINE ████████  │  ← Massive condensed text
│   ██ subtitle here █████████ │
│                              │
│          [CTA Button]        │
│                              │
└──────────────────────────────┘
Full-bleed background image underneath
```

**CSS Structure**:
```css
.slide { position: relative; background-size: cover; }
.overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.8), rgba(0,0,0,0.2));
}
.content { position: relative; z-index: 2; }
```

### 2. Split Screen (Image + Content)
Half image, half content. Classic corporate-meets-creative layout.

```
┌──────────────┬───────────────┐
│              │               │
│              │  HEADLINE     │
│   [IMAGE]    │               │
│              │  Body text    │
│              │  goes here    │
│              │               │
└──────────────┴───────────────┘
```

### 3. Card Grid (Netflix/Spotify Style)
Multiple content cards in a grid — Urrutia's brand-inspired template signature.

```
┌──────────────────────────────┐
│  Section Title               │
│                              │
│  ┌──────┐ ┌──────┐ ┌──────┐ │
│  │      │ │      │ │      │ │
│  │ Card │ │ Card │ │ Card │ │
│  │      │ │      │ │      │ │
│  └──────┘ └──────┘ └──────┘ │
│  ┌──────┐ ┌──────┐ ┌──────┐ │
│  │ Card │ │ Card │ │ Card │ │
│  └──────┘ └──────┘ └──────┘ │
└──────────────────────────────┘
```

### 4. Timeline / Horizontal Flow
Sequential content flowing left to right with connecting elements.

```
┌──────────────────────────────┐
│           TIMELINE           │
│                              │
│  ●────────●────────●────────●│
│  2020     2021     2022  2023│
│  Text     Text     Text  Text│
│                              │
└──────────────────────────────┘
```

### 5. Magazine / Editorial Spread
Asymmetric layout with large hero image and text wrapping around it.

```
┌──────────────────────────────┐
│ HEADLINE                     │
│ GOES HERE                    │
│ ┌────────────┐               │
│ │            │  Body text    │
│ │  LARGE     │  wraps around │
│ │  IMAGE     │  the image    │
│ │            │  creating an  │
│ │            │  editorial    │
│ └────────────┘  feel.        │
└──────────────────────────────┘
```

### 6. Centered Focus (Minimal)
Single centered element with maximum whitespace. For impact statements.

```
┌──────────────────────────────┐
│                              │
│                              │
│                              │
│      "Impact Statement"      │
│       — Attribution          │
│                              │
│                              │
│                              │
└──────────────────────────────┘
```

### 7. Data Dashboard
Multiple data visualizations arranged in a grid with consistent styling.

```
┌──────────────────────────────┐
│  Dashboard Title             │
│  ┌──────────┐ ┌────────────┐│
│  │ Chart 1  │ │  Big       ││
│  │          │ │  Number    ││
│  └──────────┘ └────────────┘│
│  ┌──────────┐ ┌────────────┐│
│  │ Chart 2  │ │ Key Metric ││
│  └──────────┘ └────────────┘│
└──────────────────────────────┘
```

### 8. Collectible Cards / Flipping Cards
Individual cards that flip or animate to reveal content — Urrutia's interactive pattern.

```
┌──────────────────────────────┐
│                              │
│   ┌────┐  ┌────┐  ┌────┐    │
│   │FRON│  │FRON│  │BACK│    │
│   │ T  │  │ T  │  │    │    │
│   │    │  │    │  │ ★  │    │
│   └────┘  └────┘  └────┘    │
│                              │
└──────────────────────────────┘
Cards flip on click/hover to reveal back side
```

### 9. SWOT / Quadrant
Four-quadrant layout for comparisons, SWOT analysis, or categorized content.

```
┌──────────────┬───────────────┐
│  Strengths   │  Weaknesses   │
│              │               │
│  • Item 1    │  • Item 1     │
│  • Item 2    │  • Item 2     │
├──────────────┼───────────────┤
│  Opportunities│  Threats     │
│              │               │
│  • Item 1    │  • Item 1     │
│  • Item 2    │  • Item 2     │
└──────────────┴───────────────┘
```

### 10. Team / Profile Grid (Instagram-Inspired)
Profile cards with circular images and key info, inspired by social media layouts.

```
┌──────────────────────────────┐
│         MEET THE TEAM        │
│                              │
│   (○)      (○)      (○)     │
│   Name     Name     Name    │
│   Title    Title    Title   │
│                              │
│   (○)      (○)      (○)     │
│   Name     Name     Name    │
└──────────────────────────────┘
```

## Spacing & Grid System

- **Slide padding**: 5-8% from each edge (never place content at the very edge)
- **Gap between elements**: Use consistent 16px / 24px / 32px / 48px spacing scale
- **Grid**: 12-column grid for complex layouts, 2-4 columns for content
- **Vertical rhythm**: Maintain consistent spacing between all text blocks

## Responsive Considerations (for HTML slides)

- Design at **1920x1080** (Full HD 16:9)
- Use `vw`/`vh` units for scalable elements
- Use `clamp()` for responsive font sizes: `font-size: clamp(1.5rem, 4vw, 4rem)`
- Test at both 1920x1080 and 1280x720
