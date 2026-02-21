# Typography & Text Techniques

## Luis Urrutia's Text Hierarchy System

### Level 1: Hero Headlines
- **Size**: 200-300pt (or 8-15vw in CSS)
- **Weight**: Extra Black / Black / 900
- **Font**: Condensed sans-serif (Futura Extra Black Condensed, Bebas Neue, Anton, Impact)
- **Case**: ALL CAPS
- **Letter-spacing**: -2% to -5% (tight)
- **Color**: White on dark, or filled with image via text mask

### Level 2: Section Headers
- **Size**: 48-72pt (or 3-5vw)
- **Weight**: Bold / 700
- **Font**: Same family as hero, or complementary sans-serif
- **Case**: Title Case or ALL CAPS
- **Letter-spacing**: 0 to +2%

### Level 3: Body Text
- **Size**: 24-32pt (or 1.2-1.8vw)
- **Weight**: Regular / 400
- **Font**: Clean sans-serif (Inter, Open Sans, Lato, Roboto)
- **Case**: Sentence case
- **Line-height**: 1.4-1.6

### Level 4: Captions/Labels
- **Size**: 14-18pt (or 0.8-1vw)
- **Weight**: Medium / 500 or Light / 300
- **Color**: 60-70% opacity of primary text color

## Creative Text Techniques

### 1. Text Mask (Image Through Text)
**The Urrutia signature technique.** Text acts as a window showing the background image.

**CSS Implementation**:
```css
.text-mask {
  font-size: 12vw;
  font-weight: 900;
  background-image: url('hero-image.jpg');
  background-size: cover;
  background-position: center;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
}
```

### 2. Text Behind Image (Layered Depth)
Text appears behind a foreground element, creating depth.

**CSS Implementation**:
```css
.slide {
  position: relative;
}
.background-text {
  font-size: 15vw;
  font-weight: 900;
  z-index: 1;
  color: rgba(255,255,255,0.3);
}
.foreground-image {
  position: absolute;
  z-index: 2;
  /* PNG with transparent background */
}
.overlay-text {
  position: absolute;
  z-index: 3;
}
```

### 3. Gradient Text
Text filled with a gradient instead of solid color.

```css
.gradient-text {
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

### 4. Text with Stroke (Outline Only)
Hollow text that lets background show through.

```css
.stroke-text {
  font-size: 12vw;
  font-weight: 900;
  -webkit-text-stroke: 2px white;
  -webkit-text-fill-color: transparent;
  color: transparent;
}
```

### 5. Fly-Through Text
Text zooms from large to small (or vice versa) during transition, creating a "flying through" effect.

```css
.fly-through {
  animation: flyThrough 2s ease-in-out;
}
@keyframes flyThrough {
  from { transform: scale(5); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}
```

### 6. Kinetic Typography
Text elements animate individually — words appear one at a time, or characters stagger in.

```css
.word {
  opacity: 0;
  transform: translateY(20px);
  animation: wordIn 0.5s ease forwards;
}
.word:nth-child(1) { animation-delay: 0s; }
.word:nth-child(2) { animation-delay: 0.15s; }
.word:nth-child(3) { animation-delay: 0.3s; }

@keyframes wordIn {
  to { opacity: 1; transform: translateY(0); }
}
```

## Font Pairing Recommendations (Urrutia Style)

| Headline | Body | Vibe |
|----------|------|------|
| Bebas Neue | Inter | Modern, clean |
| Anton | Roboto | Bold, tech |
| Montserrat Black | Montserrat Regular | Unified, professional |
| Oswald | Lato | Editorial, magazine |
| Futura Condensed Bold | Futura Book | Classic, refined |
| Poppins Black | Poppins Regular | Friendly, approachable |

## Text Animation Best Practices

1. **Enter from a consistent direction** — don't have text flying in from all sides
2. **Stagger, don't simultaneous** — elements appearing one by one reads better than all at once
3. **Match motion to meaning** — rising text for growth, falling for decline, sliding for timelines
4. **Keep it fast** — text animations should be 300-600ms per element, with 100-200ms stagger
5. **No bouncing** — avoid bounce/elastic easing on text; use ease-out or ease-in-out
