# Cinematic Presentation Effects

Based on Luis Urrutia's LinkedIn Learning course "PowerPoint: Transforming Presentations with Cinematic Effects" and his viral tutorial content.

## Philosophy

Treat each slide transition as a **camera movement**. Presentations should feel like watching a film, not flipping through pages. Every motion should have purpose and direction.

## Camera Movement Types

### 1. Zoom In (Push In)
**Effect**: Camera moves closer to subject, creating focus/intensity.
- Scale background image from 100% to 120-140%
- Simultaneously fade in overlaying text/content
- Duration: 2-3 seconds
- **Use for**: Revealing detail, creating intimacy, emphasizing a key point

**CSS**: `transform: scale(1) → scale(1.3)` with `transition: 2s ease-in-out`

### 2. Zoom Out (Pull Back)
**Effect**: Camera reveals the bigger picture.
- Scale from 140% to 100%, revealing more of the scene
- New content elements appear at the edges
- **Use for**: Context reveals, showing the full picture, "zooming out" from detail

**CSS**: `transform: scale(1.4) → scale(1)` with content `opacity: 0 → 1` delayed

### 3. Dolly Zoom (Grow/Shrink)
**Effect**: Background zooms in while foreground zooms out (or vice versa) — the Hitchcock vertigo effect.
- Background scales up while foreground text scales down
- Creates disorienting, attention-grabbing effect
- **Use sparingly**: Once per presentation maximum

**CSS**: Animate parent `scale()` and child `scale()` in opposite directions simultaneously.

### 4. Camera Pan (Horizontal Slide)
**Effect**: Viewport slides left/right to reveal new content, like panning a camera.
- Content slides horizontally off-screen as new content enters
- Use Push transition (PPT) or `translateX()` (CSS)
- Keep some elements fixed (like a persistent header) for continuity
- **Use for**: Sequential content, timelines, before/after comparisons

**CSS**: `transform: translateX(0) → translateX(-100vw)` on container

### 5. Camera Tilt (Vertical Slide)
**Effect**: Viewport slides up/down.
- Similar to pan but vertical — great for scrolling reveals
- Content enters from bottom for "rising" energy, from top for "descending/revealing"
- **Use for**: Scroll-style reveals, data that builds bottom-up

**CSS**: `transform: translateY(0) → translateY(-100vh)`

### 6. Parallax Scroll
**Effect**: Background moves slower than foreground, creating depth.
- Move background image slightly while foreground content moves more
- Creates natural feeling of depth and dimension
- Luis's technique: Slightly enlarge background while scrolling content = parallax
- **Use for**: Any scrolling/panning transition to add cinematic depth

**CSS**: Different `translateY()` speeds on `position: fixed` background vs scrolling foreground

## Image Effects

### Color Grading
- Apply warm/cool tints to images for mood
- **Warm** (orange/amber overlay): energy, optimism, nostalgia
- **Cool** (blue/teal overlay): professionalism, technology, calm
- Use `mix-blend-mode: multiply` or `overlay` with a colored div

### Artistic Blur
- Background blur (`blur(8-15px)`) keeps focus on foreground text
- Selective blur on non-featured elements (see Morph blur technique)
- Motion blur effect via `blur()` + slight `translateX()` for speed feeling

### Double Exposure
- Layer two images with `mix-blend-mode: screen` or `multiply`
- Portrait + texture/landscape = dramatic double exposure
- Reduce top image opacity to 60-80% for subtlety

### Vignette
- Dark gradient overlay from edges to center
- `radial-gradient(ellipse at center, transparent 50%, rgba(0,0,0,0.7) 100%)`
- Draws eye to center content

## Video Backgrounds
- Use short (5-15s) looping video clips as slide backgrounds
- Keep video subtle (slow motion, low contrast)
- Apply dark overlay (40-60% black) so text remains readable
- HTML: `<video autoplay muted loop>` with `position: absolute; z-index: -1`

## 3D Model Integration
- Rotate 3D models between slides for interactive feel
- Use CSS `transform: rotateY()` for simulated 3D on flat elements
- Perspective property on parent: `perspective: 1000px`

## Transition Timing Guidelines

| Effect | Duration | Easing | When to Use |
|--------|----------|--------|-------------|
| Quick cut | 0ms | none | Dramatic emphasis, data reveals |
| Fade | 500-800ms | ease | Between unrelated sections |
| Morph/Pan | 1.5-2.5s | ease-in-out | Related content transitions |
| Cinematic zoom | 2-3s | ease-in-out | Key reveals, section openers |
| Slow reveal | 3-5s | ease-out | Dramatic moments, finales |
