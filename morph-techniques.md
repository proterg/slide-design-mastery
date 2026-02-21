# Morph Transition Techniques

Morph is Luis Urrutia's signature PowerPoint feature. It creates smooth animations between slides by automatically transitioning shared objects. These principles translate to CSS/JS animations in HTML presentations.

## Core Morph Principle

Morph works by matching identical objects between two consecutive slides and animating the difference. Objects can be **moved, resized, rotated, recolored, and morphed** all at once.

**Golden Rule**: Keep objects identical across consecutive slides, change only position/size/rotation.

## Technique 1: Cinematic Scrolling Image Reveal

**Effect**: Content scrolls up like a movie credits/reveal, with masked text showing a background image.

**Steps (PowerPoint)**:
1. Insert full-slide high-quality background image
2. Create a large rectangle covering the slide
3. Edit the rectangle's points to create a wavy top edge (organic, fluid feel)
4. Add massive centered text (Futura Extra Black Condensed, 260pt)
5. Select both shape + text → Shape Format → Merge Shapes → Combine (cuts text from shape)
6. Fill the combined shape with black (creates text mask showing image through the letters)
7. Add content boxes above the mask layer
8. Duplicate slide, move all elements downward (simulates scrolling up)
9. Slightly enlarge the background image (adds subtle parallax/zoom)
10. Apply Morph transition to the second slide

**HTML/CSS equivalent**: Use `clip-path`, `mix-blend-mode`, or SVG text masks with `transform: translateY()` animations and `scale()` for parallax.

## Technique 2: Abstract 3D Reveal with Layered Elements

**Effect**: Elements appear to float in 3D space, revealing content as the camera moves.

**Steps**:
1. Apply gradient background (dark to darker)
2. Create abstract wavy divider shapes
3. Layer transparent PNG images at different depths (some in front, some behind dividers)
4. Duplicate slide, reposition images downward/outward
5. Move text boxes off-screen on first slide, centered on second
6. Apply Morph — creates illusion of 3D camera movement

**HTML/CSS equivalent**: Use `transform: translate3d()` with `perspective` on parent, animate different `z-index` layers at different speeds.

## Technique 3: Focus Spotlight (Blur Reveal)

**Effect**: Images start blurred, then sharpen as they become the focus — like a camera racking focus.

**Steps**:
1. Place multiple images on slide, sized progressively
2. Apply Artistic Effects → Blur (100% radius) to all except the featured image
3. Duplicate slide, enlarge the next image to feature, blur the previous one
4. Apply Morph across all slides

**HTML/CSS equivalent**: Use `filter: blur()` with CSS transitions. Animate from `blur(20px)` to `blur(0)` for focus-in effect.

## Technique 4: Infinite Zoom (Postcards Effect)

**Effect**: Camera appears to zoom infinitely into nested frames, each revealing new content.

**Steps**:
1. Create a "postcard" frame on slide (image with border)
2. Place a smaller version of the next slide's content inside the frame
3. Duplicate, scale up the small element to fill the slide
4. Add the next postcard at the new smaller scale
5. Chain multiple slides — creates infinite zoom illusion

**HTML/CSS equivalent**: Nested `scale()` transforms with `transform-origin: center`.

## Technique 5: Seamless Slide Navigation

**Effect**: Slides appear to exist on a single large canvas; clicking navigates spatially.

**Steps**:
1. Design content for multiple slides on one conceptual canvas
2. Each slide shows one section; adjacent slides shift the viewport
3. Use Morph to animate between sections
4. Elements at the edges hint at adjacent content

**HTML/CSS equivalent**: Large container with `overflow: hidden` and `transform: translateX/Y()` to pan between sections.

## Technique 6: Planet/Object Orbit

**Effect**: Objects orbit around a central element, creating engaging data visualizations.

**Steps**:
1. Place central element (planet, logo, hub)
2. Position orbiting elements around it
3. Duplicate, rotate orbiting elements to new positions
4. Apply Morph — objects smoothly orbit

**HTML/CSS equivalent**: `transform: rotate()` with `transform-origin` set to the center of the orbit circle.

## Key Morph Rules for Any Platform

- **Object consistency**: Same element ID/class between states for smooth interpolation
- **Progressive modification**: Small changes per transition — don't change everything at once
- **Duration**: 1.5-3 seconds for cinematic feel, 0.5-1s for quick transitions
- **Easing**: `ease-in-out` for natural motion, `cubic-bezier(0.4, 0, 0.2, 1)` for Material-style
- **One primary motion per transition**: Don't move AND rotate AND scale simultaneously (pick dominant motion)
