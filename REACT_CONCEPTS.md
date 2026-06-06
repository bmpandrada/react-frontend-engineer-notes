# React Concepts Reference

A progressive reference for the Employee Management Dashboard. Read one concept at a time as you encounter it in the roadmap.

---

## Components

### Definition
A component is a JavaScript function (or class) that returns JSX describing a piece of UI. Components let you split the interface into independent, reusable pieces.

### When to Use
- Any time a UI section has a clear name (`EmployeeRow`, `SearchBar`)
- When the same markup repeats with different data
- When you want to isolate logic and styling

### When NOT to Use
- Splitting every `<div>` into its own file (over-fragmentation)
- Creating a component for one line of text that never repeats

### Real-World Example
```jsx
function EmployeeRow({ employee }) {
  return (
    <tr>
      <td>{employee.name}</td>
      <td>{employee.department}</td>
    </tr>
  );
}
```

### Interview Explanation
> "Components are the building blocks of React. They're functions that accept props and return UI. React reconciles the virtual DOM when props or state change and updates only what's necessary."

---

## Props

### Definition
Props (properties) are read-only inputs passed from parent to child. They flow **one direction: down**.

### When to Use
- Passing data to child components
- Passing callback functions for events (`onDelete`, `onEdit`)
- Configuring reusable components (`variant`, `size`)

### When NOT to Use
- Mutating props inside the child (never do this)
- Passing everything from App when Context or composition would be cleaner (Phase 6+)

### Real-World Example
```jsx
function EmployeeList({ employees, onDelete }) {
  return (
    <tbody>
      {employees.map(emp => (
        <EmployeeRow key={emp.id} employee={emp} onDelete={onDelete} />
      ))}
    </tbody>
  );
}
```

### Interview Explanation
> "Props are immutable from the child's perspective. If a child needs to change data, it calls a callback prop and the parent updates state."

---

## State

### Definition
State is data that changes over time and affects what the UI renders. When state updates, React re-renders the component.

### When to Use
- Form input values
- Lists that grow/shrink (employees array)
- UI toggles (modal open/closed)
- Loading/error flags

### When NOT to Use
- Values derivable from other state (compute in render instead)
- Static configuration (use constants)
- Server data without sync needs (consider fetch + state, or Redux/React Query later)

### Real-World Example
```jsx
const [employees, setEmployees] = useState(initialEmployees);
const [isFormOpen, setIsFormOpen] = useState(false);
```

### Interview Explanation
> "State is private to a component unless lifted. Lifting state means moving it to the closest common ancestor so siblings can share it."

---

## Lifecycle (Class Components)

### Definition
Lifecycle methods are hooks in class components that run at specific points: mount, update, unmount. In modern React, **useEffect replaces all of them**.

See [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) for the full mapping.

### When to Use (Classes — Legacy)
- Maintaining old class-based codebases
- Understanding interview questions about lifecycle

### When NOT to Use
- New projects — use function components + hooks

### Interview Explanation
> "`componentDidMount` maps to `useEffect(fn, [])`. `componentDidUpdate` maps to `useEffect(fn, [deps])`. `componentWillUnmount` maps to the cleanup function returned from useEffect."

---

## useState

### Definition
`useState` returns a state value and a setter function. Calling the setter schedules a re-render.

```jsx
const [count, setCount] = useState(0);
```

### When to Use
- Simple independent state values
- Boolean toggles, strings, numbers
- Small arrays/objects when updates are straightforward

### When NOT to Use
- Complex interdependent state (use `useReducer`)
- State that many distant components need (use Context or Redux)
- Expensive derived values (compute with useMemo)

### Real-World Example — Add Employee
```jsx
function handleAdd(newEmployee) {
  setEmployees(prev => [...prev, { ...newEmployee, id: Date.now() }]);
}
```

### Interview Explanation
> "useState uses functional updates — `setState(prev => ...)` — when the new state depends on the previous state, especially inside async callbacks."

---

## useEffect

### Definition
`useEffect` runs side effects after render: fetching data, subscriptions, DOM manipulation, timers.

```jsx
useEffect(() => {
  // effect
  return () => { /* cleanup */ };
}, [dependencies]);
```

### When to Use
- Fetching data on mount
- Syncing with external systems (localStorage, WebSocket)
- Setting up timers or event listeners

### When NOT to Use
- Transforming data for display (do in render or useMemo)
- Handling user events (use event handlers)
- Every time you want to "run code" — effects are for synchronization

### Real-World Example — Fetch Employees
```jsx
useEffect(() => {
  let cancelled = false;

  async function load() {
    setLoading(true);
    try {
      const data = await fetchEmployees();
      if (!cancelled) setEmployees(data);
    } finally {
      if (!cancelled) setLoading(false);
    }
  }

  load();
  return () => { cancelled = true; };
}, []);
```

### Interview Explanation
> "useEffect syncs React with the outside world. The dependency array controls when it re-runs. Empty array = mount only. No array = every render (rarely what you want)."

---

## useMemo

### Definition
`useMemo` caches the result of an expensive computation between renders. It recalculates only when dependencies change.

```jsx
const sorted = useMemo(
  () => [...employees].sort((a, b) => a.name.localeCompare(b.name)),
  [employees]
);
```

### When to Use
- Expensive sort/filter on large lists
- Referential equality needed for downstream memoization
- Preventing re-computation on unrelated re-renders

### When NOT to Use
- Cheap operations (filtering 20 items)
- "Just in case" optimization
- Storing side effects (use useEffect)

### Interview Explanation
> "useMemo is a performance optimization, not a semantic guarantee. React may discard the cache. Profile first — premature useMemo adds complexity."

---

## useCallback

### Definition
`useCallback` returns a memoized version of a callback. It only changes when dependencies change.

```jsx
const handleDelete = useCallback((id) => {
  setEmployees(prev => prev.filter(e => e.id !== id));
}, []);
```

### When to Use
- Passing callbacks to `React.memo` wrapped children
- Dependencies of other hooks that need stable references

### When NOT to Use
- Every handler by default
- When child is not memoized (no benefit)

### Interview Explanation
> "useCallback preserves referential equality. It's useful when a memoized child compares props with shallow equality and would re-render on every new function reference."

---

## React.memo

### Definition
`React.memo` is a higher-order component that skips re-rendering if props are shallowly equal to the previous render.

```jsx
const EmployeeRow = React.memo(function EmployeeRow({ employee, onDelete }) {
  return (/* ... */);
});
```

### When to Use
- List items that re-render often while siblings change (pagination, search)
- Pure presentational components with expensive render

### When NOT to Use
- Components that always receive new props
- Top-level components (App always re-renders anyway)
- Before measuring — adds comparison overhead

### Interview Explanation
> "React.memo is like PureComponent for functions. Pair it with useCallback for handlers and useMemo for objects passed as props."

---

## Context API

### Definition
Context lets you pass data through the component tree without manually threading props at every level.

```jsx
const EmployeeContext = createContext(null);

function EmployeeProvider({ children }) {
  const value = { employees, addEmployee, deleteEmployee };
  return (
    <EmployeeContext.Provider value={value}>
      {children}
    </EmployeeContext.Provider>
  );
}

function useEmployees() {
  const ctx = useContext(EmployeeContext);
  if (!ctx) throw new Error('useEmployees must be used within EmployeeProvider');
  return ctx;
}
```

### When to Use
- Theme, auth user, locale (low-frequency updates)
- Medium apps where prop drilling becomes painful
- Shared CRUD state across distant components

### When NOT to Use
- High-frequency updates (every keystroke) on a large tree — causes wide re-renders
- As a full Redux replacement for complex async + middleware needs
- When only 2 levels need the data

### Interview Explanation
> "Context solves prop drilling. It doesn't replace a state manager's DevTools, middleware, or predictable action dispatch. Split contexts to limit re-render scope."

---

## useReducer

### Definition
`useReducer` manages state with a reducer function `(state, action) => newState`, similar to Redux.

```jsx
const [state, dispatch] = useReducer(employeeReducer, initialState);

dispatch({ type: 'DELETE_EMPLOYEE', payload: { id: 3 } });
```

### When to Use
- Multiple sub-values in state that update together
- Next state depends on previous in complex ways
- You want action types for traceability

### When NOT to Use
- One or two simple useState values
- When team already standardized on Redux for global state

### Interview Explanation
> "useReducer is Redux's little sibling for local state. Use it when state transitions become a switch statement of setters."

---

## Redux Toolkit

### Definition
Redux Toolkit (RTK) is the official, opinionated way to write Redux. It includes `createSlice`, `configureStore`, and `createAsyncThunk`.

```jsx
const employeesSlice = createSlice({
  name: 'employees',
  initialState: { items: [], loading: false },
  reducers: {
    addEmployee: (state, action) => {
      state.items.push(action.payload); // Immer allows "mutating" syntax
    },
  },
  extraReducers: (builder) => {
    builder.addCase(fetchEmployees.fulfilled, (state, action) => {
      state.items = action.payload;
      state.loading = false;
    });
  },
});
```

### When to Use
- Large apps with many components reading/writing same state
- Need for Redux DevTools, middleware, time-travel debugging
- Teams wanting predictable, testable state transitions
- Complex async flows with loading/error per request

### When NOT to Use
- Small apps where Context + useReducer suffices
- Primarily server-state apps (pair with React Query instead)
- Learning Phase 1–5 (wait until Phase 8)

### Interview Explanation
> "Redux Toolkit uses Immer so reducers can look mutative but produce immutable updates. createSlice auto-generates action creators. createAsyncThunk handles the pending/fulfilled/rejected lifecycle."

---

## Concept Selection Cheat Sheet

| I need to... | Use |
|--------------|-----|
| Show data in UI | Component + props |
| Remember user input | useState |
| Load data on mount | useEffect |
| Share logic | Custom hook |
| Share state globally (simple) | Context |
| Complex local transitions | useReducer |
| App-wide state + async + DevTools | Redux Toolkit |
| Speed up list rendering | React.memo + useCallback |
| Speed up expensive sort | useMemo |

→ See [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) and [REDUX_GUIDE.md](./REDUX_GUIDE.md) for deeper dives.
