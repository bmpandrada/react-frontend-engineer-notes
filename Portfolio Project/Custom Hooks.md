
## useScrollActive

Purpose:

- Detect when an element reaches the viewport center.
    
- Trigger animations.
    

---

# Return Values

```ts
const { ref, active } = useScrollActive();
```

---

# Usage

```tsx
<section
  ref={ref}
  className={active ? 'active' : ''}
>
```

---

# Current Usage

- Projects
    
- Skills
    
- CTA
    

---

# Benefits

- Reusable logic.
    
- Cleaner components.
    
- Centralized scroll behavior.
    

---

# Future Improvements

- IntersectionObserver
    
- Custom thresholds
    
- Reduced motion support