# Redux Guide — From Context to Redux Toolkit

Read this before **Phase 8**. By then you've built the same dashboard with useState, Context, and useReducer — you'll feel *why* Redux exists instead of memorizing definitions.

---

## Why Redux Exists

React components are great at UI. They are not great at being the **single source of truth** for an entire app's data when:

- Dozens of components read and write the same state
- State updates come from user actions, API responses, and WebSockets
- You need to debug *who changed what and when*
- Multiple teams touch the same global state

Redux extracts state **outside** the component tree into a **store** updated by **pure reducer functions** triggered by **actions**.

---

## Problems Redux Solves

| Problem | Without Redux | With Redux |
|---------|---------------|------------|
| Prop drilling | Pass props 5 levels deep | `useSelector` anywhere |
| Scattered setters | 12 useState calls in App | One reducer, typed actions |
| Debugging | console.log spaghetti | Redux DevTools time-travel |
| Async consistency | Manual loading/error per fetch | createAsyncThunk lifecycle |
| Testability | Mount entire tree | Test reducers in isolation |

---

## Redux vs Context API

```
┌────────────────────┬─────────────────────┬─────────────────────┐
│                    │    Context API      │   Redux Toolkit     │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Boilerplate        │ Low                 │ Medium (RTK helps)  │
│ DevTools           │ React DevTools only │ Redux DevTools      │
│ Middleware         │ None built-in       │ Thunks, listeners   │
│ Re-render control  │ Manual split        │ Selectors + memo    │
│ Learning curve     │ Gentle              │ Steeper             │
│ Best for           │ Theme, auth, medium │ Large apps, teams   │
└────────────────────┴─────────────────────┴─────────────────────┘
```

### When Context Is Enough (Phase 6)
- Employee dashboard with one provider
- Updates are infrequent (CRUD, not 60fps)
- One developer, no middleware needs

### When Redux Wins (Phase 8)
- Same app + async API + optimistic updates
- You want action logs for debugging
- Selectors derive filtered/sorted/paginated lists from one store
- Team needs predictable patterns

**Interview answer:**
> "Context passes data. Redux manages state with a strict unidirectional flow, DevTools, and middleware. They're not mutually exclusive — use Context for dependency injection, Redux for complex global client state."

---

## Redux Toolkit Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         UI LAYER                             │
│   Components → dispatch(action) → useSelector(state)         │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                      REDUX STORE                             │
│   configureStore({ reducer: { employees: employeesSlice }})│
└────────────────────────────┬────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
   ┌─────────┐        ┌───────────┐       ┌───────────┐
   │ Actions │───────►│  Reducers │──────►│   State   │
   └─────────┘        └───────────┘       └───────────┘
        ▲
        │
   ┌─────────┐
   │ Thunks  │ ── async API calls dispatch pending/fulfilled/rejected
   └─────────┘
```

---

## Core Concepts

### Store
The single JavaScript object holding your entire app state.

```javascript
// src/store/store.js
import { configureStore } from '@reduxjs/toolkit';
import employeesReducer from './employeesSlice';

export const store = configureStore({
  reducer: {
    employees: employeesReducer,
  },
});

// src/main.jsx
import { Provider } from 'react-redux';
import { store } from './store/store';

createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### Slice
A slice = reducer logic + actions + initial state in one file. RTK uses **Immer** so you can write "mutating" logic that's actually immutable.

```javascript
// src/store/employeesSlice.js
import { createSlice } from '@reduxjs/toolkit';

const employeesSlice = createSlice({
  name: 'employees',
  initialState: {
    items: [],
    loading: false,
    error: null,
    filters: { search: '', department: 'all' },
    sort: { field: 'name', order: 'asc' },
    pagination: { page: 1, pageSize: 10 },
  },
  reducers: {
    setSearch: (state, action) => {
      state.filters.search = action.payload;
      state.pagination.page = 1; // reset page on new search
    },
    setDepartment: (state, action) => {
      state.filters.department = action.payload;
      state.pagination.page = 1;
    },
    addEmployee: (state, action) => {
      state.items.push(action.payload);
    },
    updateEmployee: (state, action) => {
      const index = state.items.findIndex(e => e.id === action.payload.id);
      if (index !== -1) state.items[index] = action.payload;
    },
    deleteEmployee: (state, action) => {
      state.items = state.items.filter(e => e.id !== action.payload);
    },
    setSort: (state, action) => {
      state.sort = action.payload;
    },
    setPage: (state, action) => {
      state.pagination.page = action.payload;
    },
  },
});

export const {
  setSearch,
  setDepartment,
  addEmployee,
  updateEmployee,
  deleteEmployee,
  setSort,
  setPage,
} = employeesSlice.actions;

export default employeesSlice.reducer;
```

### Actions
Plain objects describing *what happened*. RTK auto-generates action creators from slice reducers.

```javascript
dispatch(addEmployee({ id: 1, name: 'Jane Doe', department: 'Engineering' }));
dispatch(setSearch('jane'));
dispatch(deleteEmployee(3));
```

### Reducers
Pure functions `(state, action) => newState`. In RTK slices, you write reducers that look mutative — Immer produces immutable updates.

**Rules:**
- No API calls inside reducers
- No `Date.now()` or random values (unless intentional)
- Same action + same state = same result

### Selectors
Functions that derive data from store state. Memoized selectors prevent unnecessary recalculation.

```javascript
// src/store/selectors.js
import { createSelector } from '@reduxjs/toolkit';

const selectEmployeesState = state => state.employees;

export const selectFilteredEmployees = createSelector(
  [selectEmployeesState],
  ({ items, filters }) => {
    return items.filter(emp => {
      const matchesSearch =
        emp.name.toLowerCase().includes(filters.search.toLowerCase()) ||
        emp.email.toLowerCase().includes(filters.search.toLowerCase());
      const matchesDept =
        filters.department === 'all' || emp.department === filters.department;
      return matchesSearch && matchesDept;
    });
  }
);

export const selectSortedEmployees = createSelector(
  [selectFilteredEmployees, selectEmployeesState],
  (filtered, { sort }) => {
    return [...filtered].sort((a, b) => {
      const aVal = a[sort.field];
      const bVal = b[sort.field];
      const cmp = String(aVal).localeCompare(String(bVal));
      return sort.order === 'asc' ? cmp : -cmp;
    });
  }
);

export const selectPaginatedEmployees = createSelector(
  [selectSortedEmployees, selectEmployeesState],
  (sorted, { pagination }) => {
    const start = (pagination.page - 1) * pagination.pageSize;
    return sorted.slice(start, start + pagination.pageSize);
  }
);
```

### Async Thunks
Functions that dispatch actions before/after async work. RTK generates `pending`, `fulfilled`, and `rejected` action types.

```javascript
import { createAsyncThunk } from '@reduxjs/toolkit';
import { fetchEmployeesFromAPI } from '../data/fetchEmployees';

export const fetchEmployees = createAsyncThunk(
  'employees/fetchEmployees',
  async (_, { rejectWithValue }) => {
    try {
      return await fetchEmployeesFromAPI();
    } catch (err) {
      return rejectWithValue(err.message);
    }
  }
);

// In slice extraReducers:
extraReducers: (builder) => {
  builder
    .addCase(fetchEmployees.pending, (state) => {
      state.loading = true;
      state.error = null;
    })
    .addCase(fetchEmployees.fulfilled, (state, action) => {
      state.loading = false;
      state.items = action.payload;
    })
    .addCase(fetchEmployees.rejected, (state, action) => {
      state.loading = false;
      state.error = action.payload;
    });
},
```

---

## Component Usage

```jsx
import { useSelector, useDispatch } from 'react-redux';
import {
  selectPaginatedEmployees,
  selectEmployeesState,
} from '../store/selectors';
import { fetchEmployees, deleteEmployee, setSearch } from '../store/employeesSlice';

function EmployeeDashboard() {
  const dispatch = useDispatch();
  const employees = useSelector(selectPaginatedEmployees);
  const { loading, error, filters } = useSelector(selectEmployeesState);

  useEffect(() => {
    dispatch(fetchEmployees());
  }, [dispatch]);

  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage message={error} />;

  return (
    <>
      <SearchBar
        value={filters.search}
        onChange={(q) => dispatch(setSearch(q))}
      />
      <EmployeeList
        employees={employees}
        onDelete={(id) => dispatch(deleteEmployee(id))}
      />
    </>
  );
}
```

---

## Data Flow Diagram

```
User clicks "Delete" on employee id=5
              │
              ▼
    dispatch(deleteEmployee(5))
              │
              ▼
    employeesSlice.reducer runs
    state.items = items.filter(id !== 5)
              │
              ▼
    Store notifies subscribers
              │
              ▼
    useSelector re-runs selectors
    Component re-renders with new list
              │
              ▼
    Redux DevTools logs:
    employees/deleteEmployee { payload: 5 }
```

---

## Migrating from useReducer (Phase 7) to Redux (Phase 8)

| Phase 7 (useReducer) | Phase 8 (Redux) |
|----------------------|-----------------|
| `employeeReducer.js` | `employeesSlice.js` |
| `dispatch({ type: 'ADD' })` | `dispatch(addEmployee(data))` |
| `useReducer` in App | `configureStore` + Provider |
| Manual selector logic in component | `createSelector` in selectors.js |
| useEffect + fetch | `createAsyncThunk` |

Your reducer logic **transfers almost 1:1** — that's intentional. Redux is not magic; it's structured useReducer at app scale.

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Mutating state outside reducers | Only update state in reducers (RTK/Immer) |
| Putting non-serializable data in store | Keep functions, Promises, DOM nodes out |
| Selecting entire store | Select minimal slices |
| Dispatching in render | Dispatch in event handlers or effects |
| Redux for everything | Server cache → React Query; local UI → useState |

---

## Interview Questions

1. **What are the three Redux principles?**
   > Single source of truth, state is read-only (only actions change it), changes via pure reducers.

2. **What does Redux Toolkit's createSlice do?**
   > Generates actions, action types, and reducers; uses Immer for immutable updates.

3. **Redux vs Context?**
   > Context for injection and simple shared state; Redux for complex global state, middleware, DevTools.

4. **What is a thunk?**
   > A function `(dispatch, getState) => {}` that can run async logic and dispatch multiple actions.

5. **Why use selectors?**
   > Encapsulate derived state, memoize expensive computations, decouple components from store shape.

---

## Installation (Phase 8 Only)

```bash
npm install @reduxjs/toolkit react-redux
```

Do not install until Phase 8. Phases 1–7 intentionally use built-in React tools.

→ Return to [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md) Phase 8 when ready.
