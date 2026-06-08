
## Breakpoints

### Desktop

```css
> 1024px
```

### Tablet

```css
1024px
```

### Mobile

```css
768px
```

---

# Grid Strategy

Projects:

```text
Desktop → 3 columns
Tablet → 2 columns
Mobile → 1 column
```

Skills:

```text
Desktop → 3 columns
Tablet → 2 columns
Mobile → 1 column
```

---

# Lessons Learned

## CSS Grid

Problem:

Uneven final card on tablet.

Solution:

```css
.skills-card:last-child {
  grid-column: 1 / -1;
}
```

---

## Flexbox

Problem:

Buttons stretched unexpectedly.

Solution:

```css
flex: 0 0 auto;
```

---

## Mobile UX

Prefer:

```css
translateY()
```

Instead of:

```css
translateX()
```

for animations.