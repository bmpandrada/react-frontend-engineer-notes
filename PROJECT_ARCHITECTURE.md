# Project Architecture — Employee Management Dashboard

This document explains how components, state, and data connect across all 8 phases. Read the section for your current phase only — don't overwhelm yourself on Day 1.

---

## Component Hierarchy

```
App
├── Layout
│   ├── Header                    (title, optional nav)
│   ├── Main
│   │   ├── DashboardToolbar
│   │   │   ├── SearchBar           (Phase 3)
│   │   │   ├── DepartmentFilter  (Phase 4)
│   │   │   └── SortControls      (Phase 5)
│   │   ├── EmployeeList
│   │   │   └── EmployeeRow[]     (memoized Phase 5)
│   │   │       └── ActionButtons (Edit / Delete)
│   │   ├── Pagination            (Phase 6)
│   │   ├── LoadingSpinner        (Phase 3)
│   │   └── ErrorMessage          (Phase 3)
│   └── Footer
├── EmployeeForm                    (Add / Edit modal — Phase 2)
└── [Provider wrappers — Phase 6+]
    └── EmployeeProvider
        └── (same tree inside)
```

### ASCII — Component Tree (Phase 6+)

```
                    ┌─────────────┐
                    │     App     │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │   EmployeeProvider      │
              └────────────┬────────────┘
                           │
                    ┌──────┴──────┐
                    │   Layout    │
                    └──────┬──────┘
           ┌───────────────┼───────────────┐
           │               │               │
    ┌──────┴──────┐ ┌──────┴──────┐ ┌──────┴──────┐
    │  Toolbar    │ │ EmployeeList│ │ EmployeeForm│
    └──────┬──────┘ └──────┬──────┘ └─────────────┘
           │               │
    ┌──────┴──────┐   ┌────┴────┐
    │ SearchBar   │   │EmployeeRow × N
    │ DeptFilter  │   └─────────┘
    │ SortControls│
    │ Pagination  │
    └─────────────┘
```

---

## Parent / Child Relationships

| Parent | Child | Relationship |
|--------|-------|--------------|
| `App` | `Layout` | App owns all state (Phases 2–5) or wraps Provider (6+) |
| `Layout` | `Main`, `Header` | Layout is presentational — no business logic |
| `EmployeeList` | `EmployeeRow` | List maps array → one row per employee |
| `EmployeeRow` | `ActionButtons` | Row passes `employee.id` and handlers |
| `App` | `EmployeeForm` | Form receives `onSubmit`, `initialValues`, `mode` |
| `DashboardToolbar` | Filter/Search/Sort | Toolbar groups controls; each is self-contained UI |

**Rule:** Data flows **down** via props (or context). Events flow **up** via callbacks (or dispatch).

---

## State Ownership by Phase

### Phase 1 — No State
```
mockEmployees.js (import) ──→ EmployeeList ──→ EmployeeRow
```
State lives nowhere in React — data is a static import.

### Phase 2 — App Owns Everything
```
App
  state: employees[], isFormOpen, editingEmployee
  handlers: handleAdd, handleEdit, handleDelete
```

### Phase 3 — App + Local UI State
```
App
  state: employees[], loading, error, searchQuery
  derived: filteredEmployees (computed in render or useMemo later)
```

### Phase 4 — Hooks Own Logic, App Owns State
```
App
  ├── useEmployees()           → CRUD handlers
  ├── useEmployeeSearch()      → filtered by query
  └── useDepartmentFilter()    → filtered by dept
```

### Phase 5 — App + Memoized Derived State
```
App
  sortedEmployees = useMemo(...)
  stableHandlers = useCallback(...)
```

### Phase 6 — Context Owns State
```
EmployeeContext
  value: { employees, addEmployee, updateEmployee, deleteEmployee,
           searchQuery, setSearchQuery, filters, pagination }
```

### Phase 7 — Reducer Owns State
```
useReducer(employeeReducer, initialState)
  state: { employees, filters, sort, pagination, ui }
  dispatch(action)
```

### Phase 8 — Redux Store Owns State
```
store.employees
  { items, loading, error, filters, sort, pagination }
```

---

## Prop Flow (Phases 1–5)

```
┌──────────────────────────────────────────────────────────────┐
│ App                                                           │
│  employees ──────────────────────────────────────────────┐   │
│  onDelete(id) ────────────────────────────────────────┐  │   │
│  onEdit(employee) ─────────────────────────────────┐  │  │   │
└──────────────────────────────────────────────────│──│──│──┘   │
                                                   │  │  │       │
                    ┌──────────────────────────────┘  │  │       │
                    │                                 │  │       │
                    ▼                                 │  │       │
           ┌─────────────────┐                        │  │       │
           │  EmployeeList   │                        │  │       │
           │  employees ◄────┼────────────────────────┘  │       │
           └────────┬────────┘                           │       │
                    │                                     │       │
         ┌──────────┴──────────┐                          │       │
         ▼                     ▼                          │       │
  ┌─────────────┐       ┌─────────────┐                    │       │
  │ EmployeeRow │       │ EmployeeRow │  ...               │       │
  │ employee    │       │ employee    │                    │       │
  │ onDelete ◄──┼───────┼─────────────┼────────────────────┘       │
  │ onEdit ◄────┼───────┼─────────────┼────────────────────────────┘
  └─────────────┘       └─────────────┘
```

**Problem this creates:** By Phase 5, `App` passes 8+ props through multiple levels → motivation for Context in Phase 6.

---

## Context Flow (Phase 6)

```
┌──────────────── EmployeeProvider ─────────────────┐
│  value = { employees, addEmployee, deleteEmployee,│
│            searchQuery, setSearchQuery, ... }      │
└─────────────────────────┬───────────────────────────┘
                          │ useContext(EmployeeContext)
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    ┌───────────┐  ┌────────────┐  ┌────────────┐
    │ SearchBar │  │ EmployeeList│  │ Pagination │
    │ setQuery  │  │ employees   │  │ page, set  │
    └───────────┘  └────────────┘  └────────────┘
```

### ASCII — Context vs Prop Drilling

```
PROP DRILLING (bad at scale):          CONTEXT (Phase 6):

App ──props──► List                    App ──► Provider ═══╗
  └──props──► Row                                          ║
      └──props──► Button              SearchBar ◄══════════╝
                                        EmployeeList ◄═══════╝
                                        Pagination ◄═════════╝
```

**Senior note:** Split contexts if needed — `EmployeeDataContext` vs `EmployeeUIContext` — to avoid re-rendering the entire tree when only pagination changes.

---

## Reducer Flow (Phase 7)

```
┌─────────────┐     dispatch({ type, payload })     ┌──────────────────┐
│  Component  │ ──────────────────────────────────► │ employeeReducer  │
│ (e.g. Form) │                                       │  (pure function) │
└─────────────┘                                       └────────┬─────────┘
       ▲                                                       │
       │              new state                                 │
       └───────────────────────────────────────────────────────┘
                          useReducer returns [state, dispatch]
```

### Action Flow Example — Delete Employee

```
User clicks Delete
       │
       ▼
dispatch({ type: 'DELETE_EMPLOYEE', payload: { id: 3 } })
       │
       ▼
employeeReducer(state, action)
       │
       ├── case 'DELETE_EMPLOYEE':
       │     return { ...state,
       │       employees: state.employees.filter(e => e.id !== action.payload.id)
       │     }
       │
       ▼
React re-renders subscribers with new state
```

### State Shape (Phase 7)

```javascript
{
  employees: [...],
  filters: {
    search: '',
    department: 'all',
  },
  sort: { field: 'name', order: 'asc' },
  pagination: { page: 1, pageSize: 10 },
  ui: { isFormOpen: false, editingId: null }
}
```

---

## Redux Flow (Phase 8)

```
┌─────────────────────────────────────────────────────────────────┐
│                         REDUX STORE                              │
│  employees: { items, loading, error, filters, sort, pagination } │
└───────────────────────────────┬─────────────────────────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
        ┌──────────┐     ┌────────────┐    ┌─────────────┐
        │  Slice   │     │  Thunks    │    │  Selectors  │
        │ reducers │     │ async API  │    │ derive data │
        └────┬─────┘     └─────┬──────┘    └──────┬──────┘
             │                 │                   │
             └────────┬────────┴───────────────────┘
                      │
                      ▼
              ┌───────────────┐
              │   Component   │
              │ useSelector   │
              │ useDispatch   │
              └───────────────┘
```

### ASCII — Full Redux Cycle

```
  UI Event                Async Thunk                    Slice
     │                         │                           │
     │  dispatch(fetchEmployees())                          │
     │ ───────────────────────►│                           │
     │                         │  pending                  │
     │                         │ ─────────────────────────►│ loading=true
     │                         │                           │
     │                         │  API call                 │
     │                         │ ──────► fetch('/api')     │
     │                         │ ◄────── data              │
     │                         │  fulfilled                │
     │                         │ ─────────────────────────►│ items=data, loading=false
     │                         │                           │
     │  useSelector(selectEmployees)                        │
     │ ◄───────────────────────────────────────────────────│
     │  re-render                                           │
```

### Component Connection

```javascript
// Read
const employees = useSelector(selectPaginatedEmployees);
const loading = useSelector(state => state.employees.loading);

// Write
const dispatch = useDispatch();
dispatch(addEmployee(newEmployee));
dispatch(fetchEmployees());
```

---

## Data Pipeline (All Phases)

The employee list the user sees is always a **pipeline**:

```
RAW DATA  →  FILTER  →  SORT  →  PAGINATE  →  RENDER
employees     search     sort      slice       EmployeeRow
              department
```

| Stage | Phase Introduced | Implementation |
|-------|------------------|----------------|
| Raw | 1 | `mockEmployees` import |
| Filter (search) | 3 | `.filter()` in render |
| Filter (dept) | 4 | custom hook |
| Sort | 5 | `useMemo` + `.sort()` |
| Paginate | 6 | `.slice(start, end)` |
| Selectors | 8 | `createSelector` in Redux |

---

## File Responsibility Map

| File | Responsibility | Phase |
|------|----------------|-------|
| `mockEmployees.js` | Seed data | 1 |
| `EmployeeList.jsx` | Map employees to rows | 1 |
| `EmployeeForm.jsx` | Controlled form, validation | 2 |
| `fetchEmployees.js` | Simulated API | 3 |
| `useEmployeeSearch.js` | Search logic | 4 |
| `useSortedEmployees.js` | Sort logic + memo | 5 |
| `EmployeeContext.jsx` | Global state provider | 6 |
| `employeeReducer.js` | All state transitions | 7 |
| `employeesSlice.js` | Redux state + actions | 8 |
| `selectors.js` | Derived store data | 8 |

---

## Architecture Decision Record (Quick Reference)

| Decision | Choice | Why |
|----------|--------|-----|
| State location (early) | Lift to App | Simplest; learn prop flow first |
| State location (late) | Redux Toolkit | Team-scale, DevTools, middleware |
| Forms | Controlled components | React-idiomatic; easy validation |
| Keys | `employee.id` | Stable identity across reorder |
| Styling | Plain CSS | No framework distraction |
| API | Mock → json-server | Learn async before Next.js fetch patterns |

---

## Before Moving to Next.js

After Phase 8, you should understand:

1. **Server vs client state** — this project is 100% client state; Next.js adds server components and caching
2. **Where state lives** — same decisions apply in App Router, but with more options (URL state, cookies, server actions)
3. **Redux vs React Query** — Redux for client UI state; server cache libraries for API data (you'll meet TanStack Query in later courses)

→ Return to [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md) for build instructions.
