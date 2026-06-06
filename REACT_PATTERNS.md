# React Patterns — Composition, Reuse, and Architecture

This guide covers the **patterns** you'll see in codebases and interviews — from basic composition to advanced state sharing. Each pattern includes when to use it, when to skip it, and how it applies to the Employee Dashboard.

---

## Pattern Overview

```
┌────────────────────────────────────────────────────────────────┐
│                    PATTERN EVOLUTION                           │
│                                                                │
│  Props ──► Lifting State ──► Context ──► useReducer ──► Redux  │
│                                                                │
│  HOC / Render Props ──► largely replaced by Custom Hooks       │
│  Presentational / Container ──► still useful mentally          │
└────────────────────────────────────────────────────────────────┘
```

Modern React favors **composition + hooks** over inheritance and heavy abstractions.

---

## 1. Component Composition

### Definition
Build UIs by nesting components and passing `children` instead of configuring everything through props.

### When to Use
- Layout shells (`Layout`, `Card`, `Modal`)
- Flexible wrappers where inner content varies
- Avoiding prop explosion on a single component

### When NOT to Use
- When a explicit named prop API is clearer (`header`, `footer` props)

### Example — Layout Pattern

```jsx
function Layout({ children }) {
  return (
    <div className="app">
      <Header title="Employee Dashboard" />
      <main>{children}</main>
      <Footer />
    </div>
  );
}

function App() {
  return (
    <Layout>
      <EmployeeList employees={employees} />
    </Layout>
  );
}
```

### Example — Compound Slot Props (Alternative)

```jsx
function DashboardLayout({ header, toolbar, children }) {
  return (
    <div>
      <header>{header}</header>
      <div className="toolbar">{toolbar}</div>
      <main>{children}</main>
    </div>
  );
}

<DashboardLayout
  header={<h1>Employees</h1>}
  toolbar={<SearchBar />}
>
  <EmployeeList />
</DashboardLayout>
```

### Interview Answer
> "Composition means building complex UIs from smaller components. React recommends composition over inheritance — you extend behavior by wrapping, not subclassing."

---

## 2. Container / Presentational (Smart / Dumb)

### Definition
Split components into:
- **Container** — data fetching, state, handlers
- **Presentational** — pure UI from props, no data logic

```
┌─────────────────────┐
│ EmployeeListPage    │  ← Container: fetch, state, handlers
│  (smart)            │
└──────────┬──────────┘
           │ props
           ▼
┌─────────────────────┐
│ EmployeeList        │  ← Presentational: just renders
│  (dumb)             │
└─────────────────────┘
```

### When to Use
- Large apps where you want testable pure UI
- Storybook-driven development (presentational components are easy to story)
- Separating Redux/context from reusable UI

### When NOT to Use
- Small apps where the split adds files without benefit
- When custom hooks achieve the same separation cleaner

### Example

```jsx
// Presentational — easy to test and reuse
function EmployeeList({ employees, onEdit, onDelete }) {
  if (employees.length === 0) {
    return <p className="empty">No employees found.</p>;
  }

  return (
    <table>
      <tbody>
        {employees.map(emp => (
          <EmployeeRow
            key={emp.id}
            employee={emp}
            onEdit={onEdit}
            onDelete={onDelete}
          />
        ))}
      </tbody>
    </table>
  );
}

// Container — wires data and logic
function EmployeeListContainer() {
  const { employees, updateEmployee, deleteEmployee } = useEmployees();
  const [editing, setEditing] = useState(null);

  return (
    <>
      <EmployeeList
        employees={employees}
        onEdit={setEditing}
        onDelete={deleteEmployee}
      />
      {editing && (
        <EmployeeForm
          initialValues={editing}
          onSubmit={updateEmployee}
          onClose={() => setEditing(null)}
        />
      )}
    </>
  );
}
```

**Senior note:** Custom hooks often replace containers. The pattern is still useful **conceptually** in interviews even if you implement it as `function Page() { const data = useEmployees(); return <List {...data} /> }`.

---

## 3. Lifting State Up

### Definition
Move shared state to the **closest common ancestor** of components that need it.

```
Before (broken — siblings can't share):

  SearchBar [query]          EmployeeList [employees]
       ✗ no connection ✗

After (lifted to App):

              App [query, employees]
             /                    \
      SearchBar                  EmployeeList
      query, setQuery            filtered employees
```

### When to Use
- Two siblings need the same state (search + list)
- Child needs to notify parent of changes (form → list)

### When NOT to Use
- State needed by many distant components → Context or Redux
- Server cache data → React Query

### Example

```jsx
function App() {
  const [employees, setEmployees] = useState(mockEmployees);
  const [searchQuery, setSearchQuery] = useState('');

  const filtered = employees.filter(e =>
    e.name.toLowerCase().includes(searchQuery.toLowerCase())
  );

  return (
    <>
      <SearchBar value={searchQuery} onChange={setSearchQuery} />
      <EmployeeList employees={filtered} onDelete={handleDelete} />
    </>
  );
}
```

### Interview Answer
> "When two components need the same state, lift it to their parent. Data flows down via props; events flow up via callbacks."

---

## 4. Custom Hooks Pattern

### Definition
Extract stateful logic into a function prefixed with `use` that can call other hooks.

### When to Use
- Same logic in multiple components
- Container logic without JSX
- Testable business rules

### When NOT to Use
- One-off logic used in one place (keep inline)
- Logic with no state or effects (use plain functions)

### Example — useEmployeeFilters

```jsx
function useEmployeeFilters(employees) {
  const [search, setSearch] = useState('');
  const [department, setDepartment] = useState('all');

  const filtered = useMemo(() => {
    return employees.filter(emp => {
      const matchesSearch =
        emp.name.toLowerCase().includes(search.toLowerCase()) ||
        emp.email.toLowerCase().includes(search.toLowerCase());
      const matchesDept =
        department === 'all' || emp.department === department;
      return matchesSearch && matchesDept;
    });
  }, [employees, search, department]);

  return { filtered, search, setSearch, department, setDepartment };
}

// Usage in App
function App() {
  const [employees, setEmployees] = useState(mockEmployees);
  const { filtered, search, setSearch, department, setDepartment } =
    useEmployeeFilters(employees);

  return (/* ... */);
}
```

### Custom Hook vs Utility Function

| | Custom Hook | Utility Function |
|---|-------------|------------------|
| Can use hooks | Yes | No |
| Naming | `useSomething` | `filterEmployees` |
| Example | `useEmployeeFilters` | `sortByName(arr)` |

**Senior note:** Custom hooks are the modern replacement for many HOC and render prop patterns.

---

## 5. Compound Components

### Definition
A set of components that work together implicitly through shared context — like `<select>` and `<option>`.

```jsx
<Modal>
  <Modal.Header>Add Employee</Modal.Header>
  <Modal.Body><EmployeeForm /></Modal.Body>
  <Modal.Footer><Button>Save</Button></Modal.Footer>
</Modal>
```

### When to Use
- Flexible UI kits (Modal, Tabs, Accordion, Dropdown)
- Consumer controls structure; library shares state

### When NOT to Use
- Simple components with fixed structure
- When explicit props are clearer for your team

### Example — Minimal Tabs

```jsx
const TabsContext = createContext(null);

function Tabs({ children, defaultTab }) {
  const [active, setActive] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }) {
  return <div className="tab-list">{children}</div>;
}

function Tab({ id, children }) {
  const { active, setActive } = useContext(TabsContext);
  return (
    <button
      className={active === id ? 'active' : ''}
      onClick={() => setActive(id)}
    >
      {children}
    </button>
  );
}

function TabPanel({ id, children }) {
  const { active } = useContext(TabsContext);
  if (active !== id) return null;
  return <div>{children}</div>;
}

Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;
```

### Interview Answer
> "Compound components share implicit state via context. They offer flexible composition without prop drilling every sub-option through one mega-component."

---

## 6. Render Props Pattern

### Definition
A component receives a function as a prop (or child) that returns JSX, sharing internal state/logic.

```jsx
<DataFetcher url="/api/employees">
  {({ data, loading, error }) => {
    if (loading) return <Spinner />;
    if (error) return <Error message={error} />;
    return <EmployeeList employees={data} />;
  }}
</DataFetcher>
```

### When to Use
- Legacy codebases
- Libraries (React Router's `<Route render>` old API)

### When NOT to Use (Modern Alternative)
- **Custom hooks** — cleaner, no wrapper hell

```jsx
// Modern replacement
function EmployeePage() {
  const { data, loading, error } = useFetchEmployees();
  if (loading) return <Spinner />;
  return <EmployeeList employees={data} />;
}
```

**Interview note:** Know render props for reading old code and interviews. Recommend hooks for new code.

---

## 7. Higher-Order Components (HOCs)

### Definition
A function that takes a component and returns a new component with extra props/behavior.

```jsx
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user } = useAuth();
    if (!user) return <Navigate to="/login" />;
    return <WrappedComponent {...props} user={user} />;
  };
}

const ProtectedEmployeeForm = withAuth(EmployeeFormPage);
```

### When to Use
- Cross-cutting concerns in legacy apps (auth, logging, analytics)
- Reading/maintaining older React code

### When NOT to Use
- New projects — custom hooks + composition
- Multiple HOCs cause "wrapper hell" and prop name collisions

### HOC vs Hook

```
HOC (old):                    Hook (modern):
withAuth(                     function Page() {
  withLoading(                  const user = useAuth();
    EmployeeList               const { data, loading } = useEmployees();
  )                            if (!user) return <Navigate ... />;
)                              if (loading) return <Spinner />;
                               return <EmployeeList employees={data} />;
                             }
```

---

## 8. Controlled vs Uncontrolled Components

### Controlled
React state is the single source of truth for input value.

```jsx
const [name, setName] = useState('');
<input value={name} onChange={e => setName(e.target.value)} />
```

**Use for:** Forms with validation, dependent fields, instant search.

### Uncontrolled
DOM holds the value; read via ref on submit.

```jsx
const nameRef = useRef();
<input ref={nameRef} defaultValue="" />
// on submit: nameRef.current.value
```

**Use for:** Simple forms, file inputs, integrating non-React widgets.

### Interview Answer
> "Controlled components sync input value with React state. Uncontrolled components let the DOM manage value and you read it when needed — typically with refs."

---

## 9. State Colocation

### Definition
Keep state as **close as possible** to where it's used.

```
❌ Everything in App/global Redux:
   modalOpen, hoverId, formErrors, employees, theme, ...

✅ Colocated:
   App: employees, filters
   EmployeeForm: form field state (until submit)
   Modal: open/close if only one consumer
```

### When to Use
- Always as default mindset
- Lift only when sharing is required

### Example

```jsx
// Form field state stays inside form until submit
function EmployeeForm({ onSubmit, initialValues }) {
  const [name, setName] = useState(initialValues?.name ?? '');
  const [email, setEmail] = useState(initialValues?.email ?? '');

  function handleSubmit(e) {
    e.preventDefault();
    onSubmit({ name, email }); // parent updates employees list
  }
}
```

**Senior note:** Over-globalizing state is a common mid-level mistake. Colocate first; lift when pain appears.

---

## 10. Provider Pattern (Context)

### Definition
Wrap subtree with a Provider that supplies shared value to all consumers.

```
EmployeeProvider
    │
    ├── SearchBar        → useEmployees()
    ├── EmployeeList     → useEmployees()
    └── Pagination       → useEmployees()
```

See [REDUX_GUIDE.md](./REDUX_GUIDE.md) and Phase 6 of [LEARNING_ROADMAP.md](./LEARNING_ROADMAP.md).

### When to Use
- Theme, auth, locale
- Medium apps avoiding prop drilling

### When NOT to Use
- High-frequency updates across large trees (performance)
- As a full Redux replacement for complex async workflows

---

## 11. Reducer Pattern

### Definition
Centralize state transitions in a pure `(state, action) => newState` function.

```jsx
function employeeReducer(state, action) {
  switch (action.type) {
    case 'ADD':
      return { ...state, employees: [...state.employees, action.payload] };
    case 'SET_SEARCH':
      return { ...state, filters: { ...state.filters, search: action.payload } };
    default:
      return state;
  }
}
```

### When to Use
- Complex interdependent state
- Many action types
- Need predictable, testable transitions

See Phase 7 in the learning roadmap.

---

## 12. Flux / Unidirectional Data Flow

```
         ┌──────────┐
         │  Action  │  user clicks Delete
         └────┬─────┘
              ▼
         ┌──────────┐
         │ Reducer/ │  compute new state
         │  Setter  │
         └────┬─────┘
              ▼
         ┌──────────┐
         │  State   │  employees without deleted row
         └────┬─────┘
              ▼
         ┌──────────┐
         │   View   │  re-render list
         └──────────┘
```

Same flow whether `useState`, `useReducer`, Context, or Redux — only the plumbing changes.

---

## 13. Error Boundary Pattern

### Definition
Class component (or library) that catches render errors in children and shows fallback UI.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    console.error(error, info);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong loading employees.</h2>;
    }
    return this.props.children;
  }
}
```

**Note:** No hook equivalent yet. Error boundaries don't catch event handler errors — use try/catch there.

### When to Use
- Wrap route sections, lazy-loaded chunks
- Prevent white screen of death

---

## 14. Portal Pattern

### Definition
Render children into a DOM node outside the parent hierarchy — typically modals and tooltips.

```jsx
import { createPortal } from 'react-dom';

function Modal({ open, children, onClose }) {
  if (!open) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')
  );
}
```

Fixes z-index and overflow clipping issues from parent CSS.

---

## Pattern Selection Guide

| Problem | Recommended Pattern |
|---------|---------------------|
| Share layout structure | Composition + `children` |
| Share state between siblings | Lift state up |
| Reuse stateful logic | Custom hook |
| Flexible modal/tabs API | Compound components |
| Global theme/auth | Context Provider |
| Complex CRUD + filters | useReducer or Redux |
| Auth guard on route | Protected route wrapper or HOC |
| Modal over clipped parent | Portal |
| Crash isolation | Error boundary |
| Legacy cross-cutting logic | HOC (migrate to hooks when possible) |

---

## Common Mistakes

| Mistake | Better Approach |
|---------|-----------------|
| Context for everything | Colocate; Context for truly shared data |
| HOC wrapper hell | Custom hooks |
| God component (500-line App) | Split + hooks + composition |
| Render props nested 4 deep | Single custom hook |
| Prop drilling 2 levels | Probably fine — don't premature optimize |
| Duplicating fetched data in Context | React Query for server state |

---

## Interview Questions & Answers

### Q1: Composition vs inheritance in React?

> React uses composition — passing children and props — instead of class inheritance. Components wrap other components to extend behavior.

### Q2: What replaced HOCs and render props?

> Custom hooks. They share logic without wrapper components and avoid prop collision.

### Q3: When do you lift state up?

> When multiple components need the same state or one component's output is another's input. Move state to the nearest common parent.

### Q4: Container vs presentational — still relevant?

> The separation mindset is relevant: isolate data logic from UI. Implementation is often a custom hook + pure component rather than two named "container" files.

### Q5: What are compound components?

> Related components sharing implicit state via context, e.g. Tabs + Tab + TabPanel. Flexible API for consumers.

### Q6: Controlled vs uncontrolled — when which?

> Controlled for validation, dynamic behavior, and React-owned state. Uncontrolled for simple submit-only forms or third-party DOM widgets.

### Q7: How do you avoid prop drilling?

> 1) Colocate state 2) Composition 3) Context 4) Redux. Don't reach for Context until drilling becomes painful — 2–3 levels is normal.

---

## Related Docs

- [REACT_CONCEPTS.md](./REACT_CONCEPTS.md) — hooks and state fundamentals
- [PROJECT_ARCHITECTURE.md](./PROJECT_ARCHITECTURE.md) — Employee Dashboard structure
- [REACT_RENDERING_GUIDE.md](./REACT_RENDERING_GUIDE.md) — how patterns affect re-renders
- [INTERVIEW_PREP.md](INTERVIEW_PREP.md) — full Q&A bank
