# Learning Roadmap — Employee Management Dashboard

Build the same dashboard in **8 phases**. Each phase adds features *and* introduces concepts. Do not skip ahead.

---

## Phase 1: Components, Props, JSX, Event Handling

**Goal:** Render a static employee table. No state yet.

### What You Build
- `App.jsx` layout (header, main, footer)
- `EmployeeList.jsx` — maps over hardcoded array
- `EmployeeRow.jsx` — displays one employee
- `Layout.jsx` — page shell

### Concepts
| Concept | Application |
|---------|-------------|
| **Components** | Split UI into reusable pieces |
| **Props** | Pass `employee` object to `EmployeeRow` |
| **JSX** | `{employee.name}`, conditional `{employee.active && ...}` |
| **Event Handling** | Wire up buttons that `console.log` (no state yet) |

### Files to Create
```
src/
  App.jsx
  components/
    Layout.jsx
    EmployeeList.jsx
    EmployeeRow.jsx
  data/
    mockEmployees.js
```

### Checkpoint
- [ ] Table renders 5+ employees from mock data
- [ ] Each row shows: name, email, department, role, status
- [ ] Delete/Edit buttons log to console on click
- [ ] You can explain: "Props flow one direction — parent to child"

### Senior Note
Use **composition** early: `Layout` wraps children via `{children}`. This pattern appears again in Context providers.

---

## Phase 2: useState, Controlled Forms, Array & Object State

**Goal:** Full CRUD with state living in `App.jsx`.

### What You Build
- Add Employee form (modal or inline)
- Edit Employee (pre-fill form)
- Delete Employee (remove from array)

### Concepts
| Concept | Application |
|---------|-------------|
| **useState** | `const [employees, setEmployees] = useState(mockEmployees)` |
| **Controlled Forms** | `value={name} onChange={(e) => setName(e.target.value)}` |
| **Array State** | Add: spread `[...employees, newEmployee]` |
| **Array State** | Delete: `employees.filter(e => e.id !== id)` |
| **Object State** | Edit: `employees.map(e => e.id === id ? {...e, ...updates} : e)` |

### Files to Create
```
src/components/
  EmployeeForm.jsx
  Modal.jsx (optional)
```

### Checkpoint
- [ ] Add employee with validation (name + email required)
- [ ] Edit updates the correct row without mutating array
- [ ] Delete removes employee and UI updates
- [ ] You can explain immutability and why `.push()` is wrong

### Common Mistakes
- Mutating state directly: `employees.push(newOne)` ❌
- Using array index as `key` when list can reorder ❌
- Forgetting to reset form after submit ❌

---

## Phase 3: useEffect, Fetching Data, Cleanup, Lifecycle Mapping

**Goal:** Load employees from mock API; add search.

### What You Build
- Simulated async fetch (setTimeout or fetch to json-server)
- Loading and error UI
- Search input that filters the list

### Concepts
| Concept | Application |
|---------|-------------|
| **useEffect(fn, [])** | Fetch on mount — like `componentDidMount` |
| **useEffect(fn, [query])** | Re-run when search changes — like `componentDidUpdate` |
| **Cleanup** | AbortController or clearTimeout on unmount |
| **Derived state** | Filtered list computed from `employees + searchQuery` |

### Files to Create
```
src/hooks/
  useFetchEmployees.js   (optional — preview of Phase 4)
src/components/
  SearchBar.jsx
  LoadingSpinner.jsx
  ErrorMessage.jsx
src/data/
  fetchEmployees.js      (simulated API)
```

### Checkpoint
- [ ] Loading spinner shows while fetching
- [ ] Error message on failed fetch
- [ ] Search filters by name/email (case-insensitive)
- [ ] You can draw the lifecycle diagram from [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md)

### Senior Note
Do **not** put fetch logic in every component. One fetch at the top — you'll extract it to a custom hook next phase.

---

## Phase 4: Custom Hooks, Reusable Logic

**Goal:** Extract filter, search, and employee logic into hooks.

### What You Build
- `useEmployeeSearch(employees, query)`
- `useDepartmentFilter(employees, department)`
- `useEmployees()` — wraps CRUD operations

### Concepts
| Concept | Application |
|---------|-------------|
| **Custom Hooks** | Share stateful logic without sharing UI |
| **Hook Rules** | Only call at top level; prefix with `use` |
| **Composition** | Combine small hooks in `App.jsx` |

### Files to Create
```
src/hooks/
  useEmployeeSearch.js
  useDepartmentFilter.js
  useEmployees.js
src/components/
  DepartmentFilter.jsx
```

### Checkpoint
- [ ] Department dropdown filters list
- [ ] Hooks are unit-testable in isolation (mental exercise)
- [ ] `App.jsx` reads like a table of contents, not a junk drawer
- [ ] You can explain: "Custom hooks extract logic; HOCs/render props are older patterns"

---

## Phase 5: useMemo, useCallback, React.memo

**Goal:** Add sorting; optimize re-renders intentionally.

### What You Build
- Sort by name, department, hire date (asc/desc)
- Memoize expensive sort/filter pipeline
- Memoize row component

### Concepts
| Concept | Application |
|---------|-------------|
| **useMemo** | `sortedEmployees = useMemo(() => sort(...), [employees, sortField, sortOrder])` |
| **useCallback** | Stable `handleDelete` reference for memoized children |
| **React.memo** | Wrap `EmployeeRow` — skip re-render if props unchanged |

### Files to Create
```
src/components/
  SortControls.jsx
src/hooks/
  useSortedEmployees.js
```

### Checkpoint
- [ ] Sort toggles asc/desc per column
- [ ] You can explain WHEN memoization helps vs hurts
- [ ] React DevTools Profiler used to verify (optional but recommended)

### Senior Note
**Do not memoize everything.** Add memoization when Profiler shows a problem or when passing callbacks to memoized children. Premature memoization adds complexity for zero gain.

---

## Phase 6: Context API, Global State

**Goal:** Remove prop drilling; add pagination.

### What You Build
- `EmployeeContext` + `EmployeeProvider`
- `useEmployeeContext()` consumer hook
- Pagination controls (page size, next/prev)

### Concepts
| Concept | Application |
|---------|-------------|
| **createContext** | Single source of truth for employees |
| **Provider** | Wrap app; pass value={{ employees, addEmployee, ... }} |
| **useContext** | Any nested component accesses state |
| **Pagination state** | `currentPage`, `pageSize`, slice filtered list |

### Files to Create
```
src/context/
  EmployeeContext.jsx
src/components/
  Pagination.jsx
```

### Checkpoint
- [ ] No CRUD props passed through 3+ levels
- [ ] Pagination shows correct slice
- [ ] You can explain Context vs prop drilling trade-offs

### When NOT to Use Context
If only 2 components need the data, keep props. Context shines when many distant leaves need the same state.

---

## Phase 7: useReducer, Reducer Pattern

**Goal:** Replace multiple `useState` calls with one reducer.

### What You Build
- `employeeReducer.js` with actions: `ADD`, `UPDATE`, `DELETE`, `SET_FILTER`, `SET_SORT`, `SET_PAGE`
- Dispatch from components instead of calling setters

### Concepts
| Concept | Application |
|---------|-------------|
| **useReducer** | `(state, action) => newState` |
| **Action objects** | `{ type: 'ADD_EMPLOYEE', payload: newEmployee }` |
| **Predictability** | All transitions in one file |

### Files to Create
```
src/reducers/
  employeeReducer.js
  employeeActions.js   (action creators — optional)
```

### Checkpoint
- [ ] All state transitions go through reducer
- [ ] You can add a new action without touching components
- [ ] You can explain: "useReducer when next state depends on previous complex state"

---

## Phase 8: Redux Toolkit, Async Thunks

**Goal:** Production-style global state; optional real API.

### What You Build
- `employeesSlice.js` with `createSlice`
- `store.js` with `configureStore`
- Async thunk: `fetchEmployees`, `addEmployeeAsync`
- Connect components via `useSelector` / `useDispatch`

### Concepts
| Concept | Application |
|---------|-------------|
| **createSlice** | Reducers + actions in one place |
| **configureStore** | DevTools, middleware |
| **createAsyncThunk** | Loading/error/data states |
| **Selectors** | `selectFilteredEmployees` with reselect pattern |

### Files to Create
```
src/store/
  store.js
  employeesSlice.js
  selectors.js
src/main.jsx              (wrap with Provider)
```

### Checkpoint
- [ ] Redux DevTools shows actions and state diffs
- [ ] Async fetch sets loading/error in slice
- [ ] You can whiteboard Redux data flow in an interview
- [ ] You can compare this phase to Phase 6 Context and articulate the trade-off

---

## Phase Comparison Table

| Concern | Phase 2 | Phase 6 | Phase 7 | Phase 8 |
|---------|---------|---------|---------|---------|
| CRUD | useState | Context | useReducer | Redux slice |
| Filters | Local state | Context | Reducer | Redux + selectors |
| DevTools | React DevTools | React DevTools | React DevTools | Redux DevTools |
| Boilerplate | Low | Medium | Medium | Higher (but RTK reduces it) |
| Best for | Learning | Medium apps | Complex local state | Large apps, teams |

---

## How to Use This Roadmap

1. **One phase per study block** (see [STUDY_PLAN.md](./STUDY_PLAN.md))
2. **Tag your git branch:** `phase-1-static`, `phase-2-usestate`, etc.
3. **After Phase 8**, refactor one feature back to Context and write down which you prefer and why
4. **Do not** install Redux until Phase 8 — you'll appreciate what it solves

→ Start building: `cd employee-dashboard && npm install && npm run dev`
