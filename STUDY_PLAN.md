# 14-Day React Refresher Study Plan

**Project:** Employee Management Dashboard  
**Time:** ~1.5–2 hours per day  
**Prerequisite:** JavaScript ES6+ (arrays, destructuring, spread, arrow functions)

Each day maps to the [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md). Read docs first, then code.

---

## Day 1 — Setup & Static UI (Phase 1)

### Topics
- Vite + React project structure
- Function components
- JSX syntax
- Props
- Event handlers (console.log only)

### Goals
- Understand how React renders a component tree
- Pass an `employee` object as a prop
- Map an array to a list with correct `key`

### Practice Tasks
1. Run `npm install && npm run dev` in `employee-dashboard/`
2. Create `mockEmployees.js` with 8 employees
3. Build `EmployeeList` and `EmployeeRow`
4. Wire Edit/Delete buttons to `console.log`

### Mini Challenge
Add a `StatusBadge` component that shows "Active" (green) or "Inactive" (gray) based on `employee.active`.

### Expected Outcome
Static table renders. You can explain props and keys without notes.

---

## Day 2 — Layout & Composition (Phase 1 continued)

### Topics
- Component composition (`children`)
- Conditional rendering
- Lists and keys (deep dive)

### Goals
- Split page into Header, Main, Footer
- Use `{condition && <Component />}` and ternary

### Practice Tasks
1. Create `Layout.jsx` with `{children}`
2. Add empty state: "No employees found" when array is empty (temporarily pass `[]`)
3. Style the table with basic CSS

### Mini Challenge
Extract `DashboardHeader` with a dynamic employee count prop: "12 Employees".

### Expected Outcome
Clean component hierarchy. Comfortable reading JSX.

---

## Day 3 — useState & Add Employee (Phase 2 start)

### Topics
- useState
- Controlled inputs
- Form submit handling
- Immutable array updates

### Goals
- Lift `employees` state to `App.jsx`
- Build controlled Add Employee form

### Practice Tasks
1. `const [employees, setEmployees] = useState(mockEmployees)`
2. Create `EmployeeForm` with fields: name, email, department, role
3. On submit: `[...employees, newEmployee]`

### Mini Challenge
Generate unique IDs with `Date.now()` or `crypto.randomUUID()`.

### Expected Outcome
Adding an employee updates the table instantly.

---

## Day 4 — Edit & Delete (Phase 2 complete)

### Topics
- Object state updates
- Form pre-fill (edit mode)
- Lifting callbacks

### Goals
- Edit existing employee immutably
- Delete with `.filter()`

### Practice Tasks
1. Add `editingEmployee` state (null or employee object)
2. Reuse `EmployeeForm` for add vs edit (`mode` prop)
3. Implement `handleDelete(id)`

### Mini Challenge
Add a confirmation dialog before delete (`window.confirm` is fine for now).

### Expected Outcome
Full CRUD works with local state. You can whiteboard immutable updates.

---

## Day 5 — useEffect & Data Fetching (Phase 3 start)

### Topics
- useEffect with `[]`
- Loading and error states
- Simulated async API

### Goals
- Replace static import with async fetch on mount
- Show spinner and error UI

### Practice Tasks
1. Create `fetchEmployees.js` with 500ms delay
2. Add `loading`, `error`, `employees` state
3. useEffect fetch on mount with cleanup flag

### Mini Challenge
Read [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) and write the mount/update/unmount mapping from memory.

### Expected Outcome
Dashboard loads data asynchronously with proper UX states.

---

## Day 6 — Search & Derived State (Phase 3 complete)

### Topics
- useEffect with dependencies
- Debouncing (stretch)
- Derived state in render

### Goals
- Filter employees by search query
- Avoid syncing derived list to state via useEffect

### Practice Tasks
1. Build `SearchBar` controlled component
2. Compute `filteredEmployees` in render from `employees + searchQuery`
3. Optional: debounce with useEffect + cleanup

### Mini Challenge
Highlight matching text in employee names (bonus UX).

### Expected Outcome
Search filters list in real time. You know why derived state beats `useEffect + setState`.

---

## Day 7 — Custom Hooks (Phase 4)

### Topics
- Extracting logic into hooks
- Hook naming and rules
- Composing hooks

### Goals
- Create `useEmployeeSearch` and `useDepartmentFilter`
- Add department dropdown filter

### Practice Tasks
1. Move search logic to `useEmployeeSearch.js`
2. Create `DepartmentFilter.jsx`
3. Combine filters in App

### Mini Challenge
Create `useEmployees()` hook that returns `{ employees, addEmployee, updateEmployee, deleteEmployee }`.

### Expected Outcome
`App.jsx` is under 80 lines. Hooks are reusable and readable.

---

## Day 8 — Review & Refactor Day

### Topics
- Code review mindset
- Component boundaries
- No new features

### Goals
- Consolidate Phases 1–4
- Fix any mutation bugs
- Improve naming and file organization

### Practice Tasks
1. Re-read [REACT_CONCEPTS.md](./REACT_CONCEPTS.md) sections for useState, useEffect, custom hooks
2. Draw component tree from memory (check against [PROJECT_ARCHITECTURE.md](./PROJECT_ARCHITECTURE.md))
3. Refactor duplicated JSX

### Mini Challenge
Explain to an imaginary junior: "Why we don't mutate state."

### Expected Outcome
Solid CRUD + search + filter app. Ready for performance phase.

---

## Day 9 — useMemo & Sorting (Phase 5 start)

### Topics
- useMemo
- Sorting arrays immutably
- Sort UI controls

### Goals
- Sort by name, department, hire date
- Toggle ascending/d descending

### Practice Tasks
1. Create `SortControls.jsx`
2. `useMemo` for sorted pipeline: filter → sort
3. Track `sortField` and `sortOrder` in state

### Mini Challenge
Click same column header to toggle asc/desc.

### Expected Outcome
Sort works without mutating original array.

---

## Day 10 — useCallback & React.memo (Phase 5 complete)

### Topics
- useCallback
- React.memo
- React DevTools Profiler

### Goals
- Memoize `EmployeeRow`
- Stable callback references

### Practice Tasks
1. Wrap `EmployeeRow` with `React.memo`
2. Wrap handlers with `useCallback`
3. Profile before/after (optional but recommended)

### Mini Challenge
Write down when memoization **hurt** vs helped (even if "no measurable difference" — that's a valid answer).

### Expected Outcome
You can justify memoization decisions in an interview, not just recite API.

---

## Day 11 — Context API & Pagination (Phase 6)

### Topics
- createContext, Provider, useContext
- Eliminating prop drilling
- Pagination math

### Goals
- Move employee state to `EmployeeContext`
- Paginate filtered/sorted list

### Practice Tasks
1. Create `EmployeeContext.jsx`
2. Replace prop drilling for CRUD handlers
3. Build `Pagination.jsx` with page size selector

### Mini Challenge
Reset to page 1 when search or filter changes.

### Expected Outcome
Context-powered dashboard with pagination. No props passed more than 2 levels.

---

## Day 12 — useReducer (Phase 7)

### Topics
- useReducer
- Action types
- Centralized state transitions

### Goals
- Replace multiple useState/Context setters with one reducer
- All mutations via `dispatch`

### Practice Tasks
1. Create `employeeReducer.js` with actions: ADD, UPDATE, DELETE, SET_SEARCH, SET_DEPARTMENT, SET_SORT, SET_PAGE
2. Wire components to dispatch
3. Compare reducer file to old Context logic

### Mini Challenge
Add `RESET_FILTERS` action.

### Expected Outcome
Single predictable state machine. Easy to add new actions.

---

## Day 13 — Redux Toolkit Setup (Phase 8 start)

### Topics
- configureStore, Provider
- createSlice
- useSelector, useDispatch

### Goals
- Migrate reducer logic to RTK slice
- Connect UI to store

### Practice Tasks
1. Read [REDUX_GUIDE.md](./REDUX_GUIDE.md) fully
2. Install `@reduxjs/toolkit` and `react-redux`
3. Create store and slice; migrate CRUD + filters

### Mini Challenge
Open Redux DevTools and trace one delete action end-to-end.

### Expected Outcome
App works identically to Phase 7 but state lives in Redux store.

---

## Day 14 — Async Thunks & Wrap-Up (Phase 8 complete)

### Topics
- createAsyncThunk
- Selectors with createSelector
- Next.js readiness

### Goals
- Fetch employees via thunk
- Memoized selectors for filter/sort/paginate pipeline
- Reflect on entire journey

### Practice Tasks
1. Implement `fetchEmployees` async thunk
2. Move derived list logic to `selectors.js`
3. Write a short comparison: useState vs Context vs useReducer vs Redux

### Mini Challenge
Deploy to Vercel/Netlify (optional). Prepare 3 interview answers from [features/FEATURES.md](./features/FEATURES.md).

### Expected Outcome
Production-style Redux app. Confident to start Next.js knowing how client state management works.

---

## Weekly Milestones

| After Day | Milestone |
|-----------|-----------|
| Day 2 | Static UI mastery |
| Day 4 | CRUD with useState |
| Day 7 | Hooks + filters |
| Day 10 | Performance patterns |
| Day 12 | useReducer |
| Day 14 | Redux Toolkit complete |

---

## Daily Routine (Recommended)

1. **10 min** — Re-read yesterday's code cold (no docs)
2. **15 min** — Read today's concept in REACT_CONCEPTS.md
3. **60 min** — Build today's tasks
4. **15 min** — Mini challenge
5. **10 min** — Write 3 bullet notes: what clicked, what's fuzzy, one interview Q&A

---

## After Day 14 — Next.js Bridge

Before starting Next.js, confirm you can answer:

1. What is the difference between server state and client state?
2. Where would URL search params fit in this dashboard?
3. Why might React Query replace Redux for the fetch layer but not for UI state?

You're ready when these feel intuitive — not when you've memorized docs.
