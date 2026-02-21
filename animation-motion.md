# Animation & Motion Design

## Urrutia's Animation Philosophy

Animation should feel like **cinematography**, not PowerPoint clipart. Every motion has purpose. Motion communicates:
- **Direction**: Where the story goes next
- **Hierarchy**: What's most important enters first
- **Continuity**: Elements morph between states, nothing pops in/out randomly
- **Emotion**: Speed and easing convey energy, calm, drama, or playfulness

## Entry Animations (In Order of Preference)

### 1. Fade Up (Most Common)
Element fades in while rising slightly. Clean, professional, universal.
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}
```
Duration: 500-800ms | Easing: ease-out | Stagger: 100-150ms

### 2. Slide In (Directional)
Element enters from a specific direction. Implies narrative flow.
```css
@keyframes slideInLeft {
  from { opacity: 0; transform: translateX(-60px); }
  to { opacity: 1; transform: translateX(0); }
}
```
Duration: 600-1000ms | Easing: ease-out

### 3. Scale In (Emphasis)
Element grows from small to full size. Draws attention.
```css
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}
```
Duration: 400-700ms | Easing: ease-out

### 4. Reveal (Clip/Mask)
Content is revealed by an expanding clip-path or moving mask.
```css
@keyframes clipReveal {
  from { clip-path: inset(0 100% 0 0); }
  to { clip-path: inset(0 0 0 0); }
}
```
Duration: 800-1200ms | Easing: ease-in-out

## Slide Transitions

### Morph / Transform
Best for related content. Elements smoothly animate between states.
```css
.slide-exit { transform: scale(1); opacity: 1; }
.slide-exit-active { transform: scale(0.95); opacity: 0; transition: 600ms ease; }
.slide-enter { transform: scale(1.05); opacity: 0; }
.slide-enter-active { transform: scale(1); opacity: 1; transition: 600ms ease; }
```

### Push (Pan)
One slide pushes another off-screen. Good for sequential/timeline content.
```css
.push-exit { transform: translateX(0); }
.push-exit-active { transform: translateX(-100%); transition: 800ms ease-in-out; }
.push-enter { transform: translateX(100%); }
.push-enter-active { transform: translateX(0); transition: 800ms ease-in-out; }
```

### Zoom Through
Camera zooms into an element which becomes the next slide's background.
```css
.zoom-exit { transform: scale(1); }
.zoom-exit-active { transform: scale(5); opacity: 0; transition: 1s ease-in; }
.zoom-enter { transform: scale(0.5); opacity: 0; }
.zoom-enter-active { transform: scale(1); opacity: 1; transition: 1s ease-out; }
```

### Cross-Fade
Simple overlap dissolve. Use when content is unrelated.
```css
.fade-exit { opacity: 1; }
.fade-exit-active { opacity: 0; transition: 400ms ease; }
.fade-enter { opacity: 0; }
.fade-enter-active { opacity: 1; transition: 400ms ease; }
```

## Stagger Patterns

### Sequential Stagger
Elements enter one after another from the same direction.
```css
.stagger-item { animation: fadeUp 500ms ease-out forwards; opacity: 0; }
.stagger-item:nth-child(1) { animation-delay: 0ms; }
.stagger-item:nth-child(2) { animation-delay: 100ms; }
.stagger-item:nth-child(3) { animation-delay: 200ms; }
.stagger-item:nth-child(4) { animation-delay: 300ms; }
```

### Cascade (Grid Stagger)
For card grids — animate left-to-right, top-to-bottom.
```css
/* For a 3-column grid */
.card:nth-child(1) { animation-delay: 0ms; }
.card:nth-child(2) { animation-delay: 80ms; }
.card:nth-child(3) { animation-delay: 160ms; }
.card:nth-child(4) { animation-delay: 240ms; }
/* etc. */
```

## Hover / Interactive States

### Card Lift (Urrutia Netflix-style)
```css
.card {
  transition: transform 300ms ease, box-shadow 300ms ease;
}
.card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}
```

### Image Zoom on Hover
```css
.image-container { overflow: hidden; }
.image-container img {
  transition: transform 500ms ease;
}
.image-container:hover img {
  transform: scale(1.1);
}
```

## Performance Rules

1. **Only animate `transform` and `opacity`** — these are GPU-accelerated
2. **Never animate `width`, `height`, `top`, `left`, `margin`, `padding`** — causes layout thrashing
3. **Use `will-change: transform`** on elements you know will animate
4. **Limit simultaneous animations** to 5-10 elements max
5. **Prefer CSS animations over JS** for simple transitions
6. **Use `requestAnimationFrame`** for complex JS-driven animations

## Easing Reference

| Name | CSS | Feel |
|------|-----|------|
| Ease Out | `cubic-bezier(0, 0, 0.2, 1)` | Natural deceleration (most common) |
| Ease In | `cubic-bezier(0.4, 0, 1, 1)` | Accelerating (for exits) |
| Ease In-Out | `cubic-bezier(0.4, 0, 0.2, 1)` | Smooth both ends (for morphs) |
| Dramatic | `cubic-bezier(0.16, 1, 0.3, 1)` | Fast start, slow finish (cinematic) |
| Snappy | `cubic-bezier(0.5, 1.25, 0.75, 1)` | Slight overshoot (playful) |
