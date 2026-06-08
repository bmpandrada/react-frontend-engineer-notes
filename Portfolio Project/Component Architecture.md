 

## Goal

Build a reusable and maintainable portfolio application using React and TypeScript.

---

# Component Structure

```text
components/
├── Button
├── SectionTitle
├── ProjectCard
├── SkillCard
├── Header
├── Hero
├── Skills
├── CTA
├── Contact
└── Footer
```

---

# Design Principles

## Reusable Components

Examples:

- Button
    
- SectionTitle
    
- ProjectCard
    
- SkillCard
    

Benefits:

- Less duplicate code.
    
- Easier maintenance.
    
- Consistent UI.
    

---

# Content Separation

UI and content should be separated.

Example:

```text
constant/
└── index.ts
```

Contains:

- Hero content
    
- Projects
    
- Skills
    
- About content
    
- Contact content
    

Benefits:

- Components remain clean.
    
- Content updates are easier.
    

---

# Future Improvements

- Add dedicated types folder.
    
- Add shared interfaces.
    
- Add feature-based folders if project grows.