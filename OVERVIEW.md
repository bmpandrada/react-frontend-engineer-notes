# Employee Management Dashboard — Overview

## What This Project Does

The **Employee Management Dashboard** is a single-page React application that lets you view, add, edit, delete, search, filter, sort, and paginate a list of employees. It starts as a simple static UI and grows feature-by-feature as you learn each React concept.

Think of it as a **guided workshop**, not a finished product. Every feature is introduced at the moment you need the concept it teaches.

---

## Why This Project Exists

| Reason | Detail |
|--------|--------|
| **React refresher** | Rebuild muscle memory for core React before moving to Next.js |
| **Progressive learning** | One concept per phase — no Redux on Day 1 |
| **Interview prep** | Each feature maps to common frontend interview topics |
| **Architecture practice** | See how local state, Context, useReducer, and Redux solve the same problems differently |
| **Portfolio-ready path** | By Phase 8 you have a complete CRUD dashboard you can deploy |

You are not copying a tutorial. You are **building the same app eight different ways** (state-wise), which is exactly what senior developers do when they choose the right tool for the job.

---

## Learning Objectives

By the end of this project you will be able to:

1. Explain the difference between **props**, **local state**, **lifted state**, **Context**, **useReducer**, and **Redux**
2. Build **controlled forms** and manage **array/object state** immutably
3. Fetch data with **useEffect**, handle loading/error states, and write **cleanup functions**
4. Extract logic into **custom hooks** and know when to memoize with **useMemo / useCallback / React.memo**
5. Map **class component lifecycle** methods to **useEffect** patterns
6. Set up **Redux Toolkit** with slices, selectors, and async thunks
7. Articulate **trade-offs** in interviews — not just recite API syntax

---

## Features

| Feature | Phase Introduced | Primary Concept |
|---------|------------------|-----------------|
| Employee List | 1 | Components, Props, JSX |
| Add Employee | 2 | useState, Controlled Forms |
| Edit Employee | 2 | Object State, Immutability |
| Delete Employee | 2 | Array State, Filter |
| Search Employee | 3 | useEffect, Derived State |
| Filter by Department | 4 | Custom Hooks |
| Sort Employees | 5 | useMemo, useCallback |
| Pagination | 6 | Context API |
| Full CRUD + Filters (global) | 7 | useReducer |
| Async fetch + persistence | 8 | Redux Toolkit |

See [features/FEATURES.md](./features/FEATURES.md) for deep dives on each feature.

---

## Folder Structure

```
projects/Reviewer/
├── OVERVIEW.md                 ← You are here
├── LEARNING_ROADMAP.md         ← Phase-by-phase build order
├── PROJECT_ARCHITECTURE.md     ← Diagrams & data/state flow
├── REACT_CONCEPTS.md           ← Concept reference
├── LIFECYCLE_GUIDE.md          ← Class lifecycle → hooks
├── REDUX_GUIDE.md              ← Redux Toolkit deep dive
├── STUDY_PLAN.md               ← 14-day schedule
├── features/
│   └── FEATURES.md             ← Per-feature teaching notes
└── employee-dashboard/         ← Vite app (built progressively)
    ├── index.html
    ├── package.json
    ├── vite.config.js
    ├── public/
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── components/         ← UI building blocks
        ├── hooks/              ← Custom hooks (Phase 4+)
        ├── context/            ← Context providers (Phase 6+)
        ├── reducers/           ← useReducer logic (Phase 7+)
        ├── store/              ← Redux store (Phase 8+)
        ├── data/               ← Mock employee data / API helpers
        └── styles/
```

> **Senior note:** Keep folders flat until you feel pain. Do not create `components/EmployeeList/components/` on Day 1. Split when a file exceeds ~150 lines or a component has a clear single responsibility.

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATA SOURCES                              │
│  Phase 1-6: mockEmployees.js (local array)                      │
│  Phase 7:   useReducer state (in-memory)                        │
│  Phase 8:   Redux store + optional API (json-server / REST)     │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     STATE LAYER                                  │
│  Phase 2: useState in App.jsx                                   │
│  Phase 6: EmployeeContext                                       │
│  Phase 7: employeeReducer + useReducer                          │
│  Phase 8: Redux slice (employeesSlice)                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   DERIVED / UI STATE                             │
│  searchQuery, departmentFilter, sortField, sortOrder, page      │
│  (computed with useMemo where appropriate — Phase 5+)           │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      COMPONENTS                                  │
│  EmployeeTable → EmployeeRow → ActionButtons                    │
│  EmployeeForm (add/edit modal)                                    │
│  SearchBar, DepartmentFilter, SortControls, Pagination          │
└─────────────────────────────────────────────────────────────────┘
```

---

## State Flow

### Phase 1 — Static (no state)
```
mockEmployees.js  →  EmployeeList (props)  →  EmployeeRow (props)
```

### Phase 2 — Local state in App
```
App [employees, setEmployees]
  ├── passes employees → EmployeeList
  └── passes onAdd/onEdit/onDelete → EmployeeForm / ActionButtons
```

### Phase 6 — Context
```
EmployeeProvider [employees, dispatch-like handlers]
  └── any child calls useEmployees() — no prop drilling
```

### Phase 7 — useReducer
```
App
  └── useReducer(employeeReducer, initialState)
        ├── state.employees
        ├── state.filters
        └── dispatch({ type: 'ADD_EMPLOYEE', payload })
```

### Phase 8 — Redux
```
Store (employeesSlice)
  ├── state.employees.items
  ├── state.employees.loading
  └── dispatch(addEmployeeAsync(payload))  ← async thunk
```

---

## React Concepts Covered

| Concept | Where You'll Use It |
|---------|----------------------|
| Components & JSX | EmployeeList, EmployeeRow, Layout |
| Props | Passing employee data down |
| Event Handling | Form submit, delete button, search input |
| useState | CRUD operations, form fields |
| Controlled Forms | Add/Edit Employee modal |
| useEffect | Search debounce, initial data fetch |
| Custom Hooks | useEmployees, useEmployeeFilters |
| useMemo / useCallback / React.memo | Sorting, pagination, row optimization |
| Context API | Global employee state |
| useReducer | Complex filter + CRUD actions |
| Redux Toolkit | Production-style global state + async |

Full reference: [REACT_CONCEPTS.md](./REACT_CONCEPTS.md)

Interview preparation: [INTERVIEW_PREP.md](./INTERVIEW_PREP.md) · Rendering: [REACT_RENDERING_GUIDE.md](./REACT_RENDERING_GUIDE.md) · Routing: [REACT_ROUTER_GUIDE.md](./REACT_ROUTER_GUIDE.md) · Patterns: [REACT_PATTERNS.md](./REACT_PATTERNS.md)

---

## Recommended Study Order

1. Read this **OVERVIEW.md**
2. Skim **REACT_CONCEPTS.md** (don't memorize — refer back)
3. Follow **STUDY_PLAN.md** day by day
4. Build using **LEARNING_ROADMAP.md** phases
5. Before each phase, read the matching section in **PROJECT_ARCHITECTURE.md**
6. When you reach Phase 8, read **REDUX_GUIDE.md** and **LIFECYCLE_GUIDE.md** as needed

**Rule:** Finish one phase completely before starting the next. Commit (or save a branch) at each phase boundary so you can compare approaches.

---

## Tech Stack

| Tool | Version Target | Why |
|------|----------------|-----|
| React | 19.x | Matches current ecosystem |
| Vite | 7.x | Fast dev server, minimal config |
| JavaScript | ES2022+ | No TypeScript yet — focus on React |
| CSS | Plain CSS modules or one CSS file | No Tailwind distraction |

Optional later: `json-server` for a fake REST API in Phase 8.

---

## What Success Looks Like

- **Day 4:** Working CRUD with local state — you can explain immutability out loud
- **Day 8:** Search, filter, sort, pagination — you know when to use useMemo
- **Day 12:** Context + useReducer versions — you can argue Redux vs Context in an interview
- **Day 14:** Redux Toolkit version deployed — you're ready to learn Next.js App Router with confidence

---

## Next Steps

→ Open [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md) and start **Phase 1**.
