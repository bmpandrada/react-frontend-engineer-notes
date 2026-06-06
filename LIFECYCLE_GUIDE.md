# Lifecycle Guide — Class Components to Hooks

Modern React uses **function components + hooks**. Class lifecycle methods still appear in interviews and legacy codebases. This guide maps every lifecycle method to its hook equivalent using the Employee Dashboard as context.

---

## The Three Lifecycle Categories

```
        MOUNT                    UPDATE                   UNMOUNT
    (born)                   (props/state change)         (destroyed)
       │                            │                          │
       ▼                            ▼                          ▼
 componentDidMount          componentDidUpdate         componentWillUnmount
       │                            │                          │
       ▼                            ▼                          ▼
 useEffect(fn, [])          useEffect(fn, [deps])      useEffect cleanup return
```

---

## Full Lifecycle Diagram (Class Component)

```
                    ┌─────────────────────┐
                    │   Component Created  │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │      render()        │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  componentDidMount   │  ← fetch employees, add listeners
                    └──────────┬──────────┘
                               │
              ┌────────────────┴────────────────┐
              │     props or state change        │
              └────────────────┬────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │      render()        │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │ componentDidUpdate   │  ← re-fetch if filter changed
                    └──────────┬──────────┘
                               │
              (repeat update cycle...)
                               │
                    ┌──────────▼──────────┐
                    │componentWillUnmount  │  ← cancel fetch, remove listeners
                    └─────────────────────┘
```

---

## componentDidMount

### What It Does
Runs **once** after the component is inserted into the DOM. Used for initial data fetching, subscriptions, and DOM setup.

### Class Example
```jsx
class EmployeeDashboard extends React.Component {
  componentDidMount() {
    fetchEmployees().then(data => this.setState({ employees: data }));
    document.title = 'Employee Dashboard';
  }
}
```

### Hook Equivalent — `useEffect(() => {}, [])`

```jsx
function EmployeeDashboard() {
  const [employees, setEmployees] = useState([]);

  useEffect(() => {
    fetchEmployees().then(setEmployees);
    document.title = 'Employee Dashboard';
  }, []); // empty deps = run once on mount

  return (/* ... */);
}
```

### Employee Dashboard Use Cases
- Fetch initial employee list
- Subscribe to WebSocket for live updates (stretch goal)
- Focus the search input on page load

---

## componentDidUpdate

### What It Does
Runs **after every re-render** when props or state change (not on initial mount). Used to react to specific prop/state changes.

### Class Example
```jsx
componentDidUpdate(prevProps, prevState) {
  if (prevState.searchQuery !== this.state.searchQuery) {
    this.logSearchAnalytics(this.state.searchQuery);
  }
}
```

### Hook Equivalent — `useEffect(() => {}, [dependency])`

```jsx
const [searchQuery, setSearchQuery] = useState('');

useEffect(() => {
  if (searchQuery) {
    logSearchAnalytics(searchQuery);
  }
}, [searchQuery]); // runs when searchQuery changes (not on first render if you guard)
```

### Fetch on Filter Change
```jsx
const [department, setDepartment] = useState('all');

useEffect(() => {
  fetchEmployeesByDepartment(department).then(setEmployees);
}, [department]);
```

### Important Difference
`componentDidUpdate` runs after **every** update — you manually compare `prevProps` vs current.

`useEffect` with deps runs only when **listed dependencies** change — more declarative.

---

## componentWillUnmount

### What It Does
Runs **once** before the component is removed from the DOM. Used for cleanup: cancel requests, clear timers, remove listeners.

### Class Example
```jsx
componentWillUnmount() {
  clearInterval(this.pollInterval);
  this.subscription.unsubscribe();
}
```

### Hook Equivalent — Cleanup Function

```jsx
useEffect(() => {
  const intervalId = setInterval(refreshEmployees, 30000);

  return () => {
    clearInterval(intervalId); // runs on unmount (and before re-run)
  };
}, []);
```

### Employee Dashboard — Cancel Fetch on Unmount

```jsx
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch('/api/employees', { signal: controller.signal });
      const data = await res.json();
      setEmployees(data);
    } catch (err) {
      if (err.name !== 'AbortError') setError(err.message);
    }
  }

  load();

  return () => controller.abort(); // cleanup = componentWillUnmount
}, []);
```

---

## useEffect Dependency Array Cheat Sheet

| Pattern | Runs When | Maps To |
|---------|-----------|---------|
| `useEffect(fn)` | Every render | Rarely needed — usually a bug |
| `useEffect(fn, [])` | Mount only | `componentDidMount` |
| `useEffect(fn, [a, b])` | When `a` or `b` changes | `componentDidUpdate` (selective) |
| `return cleanup` | Unmount + before next effect | `componentWillUnmount` |

---

## Side-by-Side: Search Feature

### Class Component (Legacy)
```jsx
class SearchableEmployeeList extends React.Component {
  state = { query: '', employees: [] };

  componentDidMount() {
    this.fetchAll();
  }

  componentDidUpdate(prevProps, prevState) {
    if (prevState.query !== this.state.query) {
      this.filterEmployees(this.state.query);
    }
  }

  componentWillUnmount() {
    if (this.debounceTimer) clearTimeout(this.debounceTimer);
  }

  handleSearch = (query) => {
    clearTimeout(this.debounceTimer);
    this.debounceTimer = setTimeout(() => {
      this.setState({ query });
    }, 300);
  };
}
```

### Function Component (Modern)
```jsx
function SearchableEmployeeList() {
  const [query, setQuery] = useState('');
  const [debouncedQuery, setDebouncedQuery] = useState('');
  const [employees, setEmployees] = useState([]);

  // Mount: fetch all
  useEffect(() => {
    fetchEmployees().then(setEmployees);
  }, []);

  // Update: debounce search input
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedQuery(query), 300);
    return () => clearTimeout(timer); // cleanup on query change + unmount
  }, [query]);

  // Derived — no effect needed
  const filtered = employees.filter(e =>
    e.name.toLowerCase().includes(debouncedQuery.toLowerCase())
  );

  return (/* render filtered */);
}
```

**Senior insight:** The filtered list is **derived state** — compute in render, don't sync with useEffect. This avoids an entire class of bugs.

---

## Common Lifecycle Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Fetch in render | Infinite loop or repeated calls | useEffect on mount |
| useEffect without deps for "run once" | Runs every render | Add `[]` |
| Setting state in useEffect that triggers same effect | Infinite loop | Fix dependency or derive in render |
| Forgetting cleanup on subscriptions | Memory leaks | Return cleanup function |
| Using useEffect to transform props → state | Stale state bugs | Compute directly in render |

---

## Interview Questions

1. **What replaces componentDidMount in hooks?**
   > `useEffect(() => { ... }, [])`

2. **When does the useEffect cleanup run?**
   > Before the effect re-runs (when deps change) and when the component unmounts.

3. **Why shouldn't you fetch data in render?**
   > Render must be pure and synchronous. Side effects belong in useEffect.

4. **What's wrong with copying props to state in useEffect?**
   > State becomes stale when props update. Derive during render instead.

5. **How do you prevent setting state on an unmounted component?**
   > Use AbortController, a `cancelled` flag, or ignore — React 18+ handles most cases gracefully but cleanup is still best practice.

---

## Visual: Effect Lifecycle with Dependencies

```
Mount
  │
  ├─► useEffect runs
  │
  │     dependency changes
  │           │
  │           ├─► cleanup runs (previous effect)
  │           │
  │           └─► useEffect runs again
  │
Unmount
  │
  └─► cleanup runs (final)
```

---

## Next Steps

- Apply mount fetch in Phase 3 of [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md)
- Compare with Redux async thunks in [REDUX_GUIDE.md](./REDUX_GUIDE.md) — thunks replace manual loading state in useEffect
