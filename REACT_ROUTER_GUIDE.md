# React Router Guide — Client-Side Routing for React Apps

React Router is the standard library for **routing in React SPAs**. You'll use it before Next.js (which has its own file-based router). This guide covers React Router v6/v7 concepts with Employee Dashboard examples and interview prep.

---

## Why Routing Exists

A single-page app (SPA) still needs multiple "pages":

```
/employees          → list all employees
/employees/new      → add form
/employees/:id      → employee detail
/employees/:id/edit → edit form
/departments        → filter by department (stretch)
```

Without a router, you'd manually toggle components with state — brittle and not shareable via URL.

**Router gives you:**
- URL ↔ UI mapping
- Browser back/forward support
- Shareable links
- Lazy-loaded code splitting per route

---

## Mental Model

```
Browser URL:  /employees/3/edit
                    │
                    ▼
            ┌───────────────┐
            │  Router       │  matches path against route config
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │ EmployeeEdit  │  receives :id param
            └───────────────┘
```

The URL is the **source of truth for which page to show**. Component state handles form inputs; the URL handles navigation.

---

## Setup (React Router v6+)

```bash
npm install react-router
```

```jsx
// src/main.jsx
import { BrowserRouter } from 'react-router';
import App from './App';

createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

```jsx
// src/App.jsx
import { Routes, Route } from 'react-router';
import Layout from './components/Layout';
import EmployeeListPage from './pages/EmployeeListPage';
import EmployeeDetailPage from './pages/EmployeeDetailPage';
import EmployeeFormPage from './pages/EmployeeFormPage';
import NotFoundPage from './pages/NotFoundPage';

function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route index element={<EmployeeListPage />} />
        <Route path="employees" element={<EmployeeListPage />} />
        <Route path="employees/new" element={<EmployeeFormPage mode="add" />} />
        <Route path="employees/:id" element={<EmployeeDetailPage />} />
        <Route path="employees/:id/edit" element={<EmployeeFormPage mode="edit" />} />
        <Route path="*" element={<NotFoundPage />} />
      </Route>
    </Routes>
  );
}
```

---

## Core APIs

| API | Purpose |
|-----|---------|
| `BrowserRouter` | Uses HTML5 history API (`/path`) |
| `HashRouter` | Uses hash (`/#/path`) — legacy, static hosting edge cases |
| `Routes` / `Route` | Declarative route config |
| `Link` | Client-side navigation (no full page reload) |
| `NavLink` | Link with active state styling |
| `useNavigate` | Programmatic navigation |
| `useParams` | Read URL params (`:id`) |
| `useSearchParams` | Read/write query string (`?dept=Engineering`) |
| `Outlet` | Render nested child routes |
| `Navigate` | Redirect component |

---

## Route Configuration Diagram

```
App
└── Route element={<Layout />}           path: /
        │
        ├── index → EmployeeListPage     URL: /
        ├── employees/new → FormPage     URL: /employees/new
        ├── employees/:id → DetailPage   URL: /employees/3
        ├── employees/:id/edit → Form    URL: /employees/3/edit
        └── * → NotFoundPage             URL: anything else
```

### Layout with Outlet (Nested Routes)

```jsx
// components/Layout.jsx
import { Outlet, NavLink } from 'react-router';

function Layout() {
  return (
    <div className="app">
      <nav>
        <NavLink to="/" end>Dashboard</NavLink>
        <NavLink to="/employees/new">Add Employee</NavLink>
      </nav>
      <main>
        <Outlet />  {/* child route renders here */}
      </main>
    </div>
  );
}
```

```
┌─────────────────────────────────────┐
│  Layout (persistent shell)          │
│  ┌───────────────────────────────┐  │
│  │  Nav: Dashboard | Add         │  │
│  └───────────────────────────────┘  │
│  ┌───────────────────────────────┐  │
│  │  <Outlet />                   │  │
│  │  → EmployeeListPage           │  │
│  │     or DetailPage             │  │
│  │     or FormPage               │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

**Why nested routes:** Header/nav stays mounted; only the outlet swaps — faster, preserves layout state.

---

## Navigation

### Declarative — Link

```jsx
import { Link } from 'react-router';

<Link to={`/employees/${employee.id}`}>View</Link>
<Link to={`/employees/${employee.id}/edit`}>Edit</Link>
```

### Programmatic — useNavigate

```jsx
import { useNavigate } from 'react-router';

function EmployeeFormPage({ mode }) {
  const navigate = useNavigate();

  function handleSubmit(data) {
    saveEmployee(data);
    navigate('/employees');           // go to list
    // navigate(-1);                   // go back
    // navigate('/employees', { replace: true }); // no back stack entry
  }
}
```

### Redirect After Action Flow

```
User submits Add Employee form
         │
         ▼
  save to state / API
         │
         ▼
  navigate('/employees')
         │
         ▼
  EmployeeListPage mounts (or re-renders)
```

---

## URL Parameters

### Path Params — `:id`

```jsx
// Route: employees/:id
import { useParams } from 'react-router';

function EmployeeDetailPage() {
  const { id } = useParams();
  const employee = employees.find(e => e.id === Number(id));

  if (!employee) return <Navigate to="/employees" replace />;

  return (
    <div>
      <h1>{employee.name}</h1>
      <p>{employee.department}</p>
      <Link to={`/employees/${id}/edit`}>Edit</Link>
    </div>
  );
}
```

### Query Params — Search & Filters

Perfect for search, filter, sort, pagination — **bookmarkable UI state**.

```jsx
import { useSearchParams } from 'react-router';

function EmployeeListPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const query = searchParams.get('q') || '';
  const department = searchParams.get('dept') || 'all';
  const page = Number(searchParams.get('page') || '1');

  function updateFilter(key, value) {
    const next = new URLSearchParams(searchParams);
    if (value) next.set(key, value);
    else next.delete(key);
    next.set('page', '1'); // reset page on filter change
    setSearchParams(next);
  }

  return (
    <>
      <input
        value={query}
        onChange={e => updateFilter('q', e.target.value)}
      />
      <select
        value={department}
        onChange={e => updateFilter('dept', e.target.value)}
      >
        <option value="all">All</option>
        <option value="Engineering">Engineering</option>
      </select>
      <EmployeeList employees={filteredEmployees} />
      <Pagination page={page} onPageChange={p => updateFilter('page', p)} />
    </>
  );
}
```

**URL example:** `/employees?q=jane&dept=Engineering&page=2`

```
Search state in URL vs React state:

React state only:     fast, lost on refresh, not shareable
URL search params:    shareable, survives refresh, back/forward works
Context/Redux:        global app state, not in URL unless synced
```

**Senior note:** For dashboards, sync **filters and pagination to URL**. Keep transient UI (modal open, hover) in local state.

---

## Route Data Loading Patterns

### Pattern 1 — Fetch in Component (useEffect)

```jsx
function EmployeeDetailPage() {
  const { id } = useParams();
  const [employee, setEmployee] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchEmployee(id).then(setEmployee).finally(() => setLoading(false));
  }, [id]);

  if (loading) return <Spinner />;
  return <EmployeeDetail employee={employee} />;
}
```

Simple. Familiar. Causes request waterfalls if nested.

### Pattern 2 — Loader (React Router Data Mode / Framework)

React Router v6.4+ and v7 support **loaders** that fetch before render:

```jsx
// Conceptual — React Router framework mode
export async function loader({ params }) {
  const employee = await fetchEmployee(params.id);
  if (!employee) throw new Response('Not Found', { status: 404 });
  return employee;
}

function EmployeeDetailPage() {
  const employee = useLoaderData();
  return <EmployeeDetail employee={employee} />;
}
```

**Benefits:** Data ready before paint, parallel loading, error boundaries integrate.

**Senior note:** Next.js App Router uses a similar idea with Server Components and `async` page components. Learn useEffect fetching first; loaders are the upgrade path.

### Pattern 3 — React Query / TanStack Query

```jsx
function EmployeeDetailPage() {
  const { id } = useParams();
  const { data, isLoading, error } = useQuery({
    queryKey: ['employee', id],
    queryFn: () => fetchEmployee(id),
  });
}
```

Best for server state caching. Common in production alongside React Router.

---

## Protected Routes

```jsx
function ProtectedRoute({ children }) {
  const { user } = useAuth(); // from Context
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

// Usage
<Route
  path="employees/new"
  element={
    <ProtectedRoute>
      <EmployeeFormPage mode="add" />
    </ProtectedRoute>
  }
/>
```

```
Request /employees/new
        │
        ▼
   user logged in? ──No──► redirect /login (save `from` location)
        │
       Yes
        │
        ▼
   render EmployeeFormPage
```

---

## Code Splitting with Lazy Routes

```jsx
import { lazy, Suspense } from 'react';

const EmployeeDetailPage = lazy(() => import('./pages/EmployeeDetailPage'));

<Route
  path="employees/:id"
  element={
    <Suspense fallback={<Spinner />}>
      <EmployeeDetailPage />
    </Suspense>
  }
/>
```

Each route loads JS on demand → smaller initial bundle.

---

## React Router vs Next.js Router

| Feature | React Router (SPA) | Next.js App Router |
|---------|-------------------|-------------------|
| Config | `<Routes>` in JSX or file routes (framework mode) | File-based `app/` folder |
| Rendering | Client-side only (SPA) | Server + Client Components |
| Data loading | useEffect, loaders, React Query | Server Components, fetch in RSC |
| URL | Same — paths and params | Same concepts |
| Deployment | Static host, CDN | Vercel, Node server |

**Bridge insight:** If you understand `useParams`, nested routes, and search params in React Router, Next.js dynamic routes (`[id]`) and `searchParams` prop will feel familiar.

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Using `<a href>` for internal links | Full page reload, state lost | Use `<Link>` |
| Not wrapping app in `BrowserRouter` | Router hooks throw errors | Router at root in main.jsx |
| `useParams` id as string vs number | `===` fails against numeric ids | `Number(id)` or compare as string consistently |
| Storing all state in URL | Cluttered, long URLs | URL for shareable filters; local state for modals |
| Relative vs absolute paths confusion | Broken nested links | Use relative paths in nested routes or leading `/` consistently |
| Missing `*` catch-all route | Blank page on unknown URLs | Add NotFound route |
| Fetching in parent when child needs param | Wrong data or double fetch | Fetch in the page that owns the param |

---

## Applying Router to Employee Dashboard (Stretch)

After Phase 4, refactor the single-page dashboard:

| Current (single page) | With Router |
|----------------------|-------------|
| Modal for Add/Edit | `/employees/new`, `/employees/:id/edit` |
| Search in state | `?q=...&dept=...&page=...` |
| Delete inline | Stay on list, optional toast |
| Detail view (new) | `/employees/:id` |

This prepares you for Next.js where each route is a file.

---

## Interview Questions & Answers

### Q1: What is client-side routing?

> The browser URL changes without a full server round-trip. JavaScript intercepts navigation, swaps components, and updates history via the History API. The server typically serves one `index.html` for all routes (SPA).

### Q2: Difference between Link and `<a>`?

> `Link` prevents default full reload and updates UI through React Router. `<a href>` requests a new document from the server. Use `<a>` for external URLs only.

### Q3: What are nested routes?

> Routes defined inside a parent route. The parent renders an `Outlet` where child routes appear. Enables shared layouts without re-mounting the shell.

### Q4: Path params vs query params?

> Path params (`/employees/:id`) identify a **resource**. Query params (`?page=2&sort=name`) modify **view/filter** of a resource. Path params are required for route matching; query params are optional.

### Q5: How do you protect a route?

> Wrap the route element in a guard component that checks auth from Context/Redux. If unauthorized, render `<Navigate to="/login" />`. Optionally store `location.state.from` to redirect back after login.

### Q6: What is React Router loader?

> A data-fetching function that runs before a route renders (v6.4+ data APIs). Returns data available via `useLoaderData`. Reduces loading flashes and enables parallel fetches.

### Q7: BrowserRouter vs HashRouter?

> `BrowserRouter` uses clean URLs (`/employees`). `HashRouter` uses hash (`/#/employees`) — useful when server can't be configured for SPA fallback. Prefer BrowserRouter with proper server rewrite rules.

### Q8: How does this relate to Next.js?

> Next.js uses file-based routing but same concepts: dynamic segments, layouts, search params. React Router prepares you; Next.js adds server rendering and file conventions.

---

## Server Configuration Note (SPA)

For `BrowserRouter`, the server must return `index.html` for all routes:

```
# Netlify _redirects
/*    /index.html   200

# Vercel vercel.json
{ "rewrites": [{ "source": "/(.*)", "destination": "/" }] }
```

Without this, refreshing `/employees/3` returns 404 from the server.

---

## Related Docs

- [REACT_PATTERNS.md](./REACT_PATTERNS.md) — layout composition with Outlet
- [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) — fetch on route change with useEffect
- [INTERVIEW_PREP.md](INTERVIEW_PREP.md) — routing interview section
- [OVERVIEW.md](./OVERVIEW.md) — Employee Dashboard features
