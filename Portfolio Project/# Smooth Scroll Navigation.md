
## Purpose

Provide a smoother navigation experience when clicking section links.

Instead of jumping instantly to a section, the page scrolls smoothly.

## Implementation

```css
html {
  scroll-behavior: smooth;
}
```

## Navigation Structure

```html
<a href="#projects">Projects</a>
<a href="#skills">Skills</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
```

## Related Sections

- Hero
- Projects
- Skills
- About
- Contact

## Benefits

- Better user experience
- More professional feel
- Works well with scroll-triggered animations

## Lessons Learned

- Simple CSS can significantly improve UX.
- Native browser smooth scrolling requires no JavaScript.
- Works naturally with section-based portfolio layouts.

## Key Takeaway

Use native browser features when possible before introducing additional JavaScript.
```