
## Overview

Goal:

- Add scroll-triggered animations to portfolio sections.
    
- Reuse a single hook across multiple components.
    
- Keep implementation simple, reusable, and maintainable.
    

---

# useScrollActive Hook

## Purpose

- Detect when an element reaches the viewport center.
    
- Toggle active/inactive animation states.
    
- Reusable across Projects, Skills, and CTA sections.
    

## Usage

```tsx
const { ref, active } = useScrollActive();

<section
  ref={ref}
  className={active ? 'section--active' : ''}
>
```

## Benefits

- Avoid duplicate scroll logic.
    
- Reuse across multiple sections.
    
- Consistent animation behavior.
    

---

# Projects Section

## Animation Style

### Inactive

```css
opacity: 0.35;
filter: grayscale(1);
```

### Active

```css
opacity: 1;
filter: grayscale(0);
transform: translateY(-4px);
```

## Notes

Desktop:

- Entire project section activates together.
    

Future Enhancement:

- Mobile per-card activation.
    

## Lessons Learned

- Grayscale reveal works well for project showcases.
    
- Subtle movement feels more professional than large animations.
    
- Small translate values (-4px) are enough.
    

---

# Skills Section

## Animation Style

### Inactive

```css
opacity: 0.35;
filter: grayscale(1);
```

### Active

```css
opacity: 1;
filter: grayscale(0);
transform: translateY(-4px);
```

## Responsive Layout

### Desktop

```text
3 columns
```

### Tablet

```text
2 columns
```

### Mobile

```text
1 column
```

## Grid Centering Problem

Issue:

```text
3 cards become uneven when switching to 2 columns.
```

Solution:

```css
.skills-card:last-child {
  grid-column: 1 / -1;
}
```

Result:

```text
[ Frontend ] [ Backend ]

[ Tools & Workflow ]
```

## Lessons Learned

- CSS Grid behaves differently from Flexbox.
    
- justify-content does not solve uneven grid layouts.
    
- grid-column can create cleaner responsive layouts.
    

---

# CTA / About Section

## Animation Style

Projects and Skills use grayscale reveal.

CTA uses directional motion instead.

### Quote

```text
Slide from Left
```

### Content

```text
Slide from Right
```

### Buttons

```text
Fade Up
```

## Initial State

```css
opacity: 0;
transform: translateX(-60px);
```

## Active State

```css
opacity: 1;
transform: translateX(0);
```

## Mobile Behavior

Instead of:

```css
translateX()
```

Use:

```css
translateY()
```

Reason:

- More natural on narrow screens.
    
- Avoids excessive horizontal movement.
    

---

# Common CSS Mistakes Found

## Invalid CSS Nesting

Wrong:

```css
.cta__quote {
  .cta__content {
  }
}
```

Reason:

- Standard CSS does not support nesting.
    
- Only Sass/SCSS supports nested selectors.
    

Correct:

```css
.cta__quote {}

.cta__content {}
```

---

## Flex Button Stretching

Issue:

```css
flex: 1;
```

Result:

```text
Buttons stretched unexpectedly.
```

Solution:

```css
flex: 0 0 auto;
```

---

## Wrapped Flex Items

To center wrapped buttons:

```css
display: flex;
flex-wrap: wrap;
justify-content: center;
```

---

# Responsive Design Lessons

## Desktop

Animations can be stronger:

```css
translateX(60px)
```

because there is more space.

## Mobile

Animations should be subtle:

```css
translateY(20px)
```

because space is limited.

---

# Portfolio Project Learnings

- Reusable hooks reduce duplicate logic.
    
- Not every section should use the same animation style.
    
- Projects and Skills work well with grayscale reveal.
    
- CTA sections work better with directional motion.
    
- Animation should adapt to screen size.
    
- Small animations usually feel more professional.
    
- Responsive behavior should be considered from the beginning.
    
- CSS Grid and Flexbox solve different layout problems.
    

---

# Future Improvements

## Animation

- Mobile per-card activation.
    
- Staggered card animations.
    
- Animation timing customization.
    

## Performance

- Replace scroll listeners with IntersectionObserver.
    
- Reduce unnecessary re-renders.
    

## Accessibility

- Respect prefers-reduced-motion.
    
- Provide motion-reduced alternatives.
    

## Portfolio V2 Ideas

- Animated project timeline.
    
- Scroll progress indicator.
    
- Page transition animations.
    
- Project detail page animations.
    

---

# Key Takeaway

A reusable animation system is easier to maintain than creating separate animation logic for every section.

Build reusable hooks first, then customize the visual effects per section.