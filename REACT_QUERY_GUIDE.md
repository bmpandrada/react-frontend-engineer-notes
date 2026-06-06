# React Query Guide — Server State for the Employee Dashboard

After Phase 3 you fetch employees with `useEffect`. That works for learning — but production apps quickly hit caching, loading, refetch, and mutation problems. **TanStack Query (React Query)** solves **server state**. This guide explains when, why, and how — with Employee Dashboard examples and interview prep.

---

## Server State vs Client State

The most important mental model for modern React interviews.

```
┌─────────────────────────────────────────────────────────────────┐
│                        APPLICATION STATE                         │
├─────────────────────────────┬───────────────────────────────────┤
│       SERVER STATE          │         CLIENT STATE              │
│  (remote, async, shared)    │  (local, sync, UI-owned)        │
├─────────────────────────────┼───────────────────────────────────┤
│ Employee list from API      │ Modal open/closed                 │
│ Single employee record      │ Search input (before debounce)    │
│ Departments from backend    │ Selected tab                      │
│ User profile from /me       │ Form field values (draft)         │
├─────────────────────────────┼───────────────────────────────────┤
│ Owned by: the server        │ Owned by: the browser / React     │
│ Source of truth: API/DB     │ Source of truth: component state  │
│ Stale? Yes — needs refetch  │ Fresh until you change it         │
├─────────────────────────────┼───────────────────────────────────┤
│ Tool: React Query           │ Tool: useState, useReducer,       │
│                             │       Context, Redux (UI state)   │
└─────────────────────────────┴───────────────────────────────────┘
```

### Employee Dashboard Mapping

| Data | Type | Tool |
|------|------|------|
| `GET /api/employees` | Server | `useQuery` |
| `POST /api/employees` | Server mutation | `useMutation` |
| Search query (local, instant) | Client | `useState` |
| Modal open for Add Form | Client | `useState` |
| Sort preference (persist?) | Client or URL | `useState` or search params |
| Auth token | Client | Context / cookie |

**Senior note:** Don't put API employee lists in Redux unless you need global client workflows around them. React Query owns fetch/cache/refetch; Redux owns UI selections and complex client orchestration if needed.

---

## Why React Query Exists

### Problems with useEffect Fetching (Phase 3 Pattern)

```jsx
// What you learned in Phase 3 — fine for learning, painful at scale
function EmployeeListPage() {
  const [employees, setEmployees] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetchEmployees()
      .then(data => { if (!cancelled) setEmployees(data); })
      .catch(err => { if (!cancelled) setError(err.message); })
      .finally(() => { if (!cancelled) setLoading(false); });
    return () => { cancelled = true; };
  }, []);
}
```

**You must manually handle:**

| Concern | Manual useEffect |
|---------|------------------|
| Loading state | `useState(true)` |
| Error state | `useState(null)` |
| Caching | Build yourself (Map, localStorage) |
| Deduping identical requests | Build yourself |
| Background refetch | Build yourself |
| Stale data indicator | Build yourself |
| Retry on failure | try/catch loops |
| Pagination cache | Very complex |
| Optimistic updates | Very complex |
| Invalidation after mutation | Refetch manually |

React Query provides all of this with conventions.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      QueryClientProvider                         │
│  (wraps App — holds cache, defaults, global config)             │
└───────────────────────────────┬─────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
   useQuery                 useMutation            useQueryClient
   'employees'              addEmployee()          invalidateQueries
        │                       │                       │
        ▼                       ▼                       ▼
   ┌─────────┐            POST /api/employees    refetch list
   │  Cache  │◄─────────────────────────────────────────┘
   │  Map    │
   └────┬────┘
        │
   ['employees'] → { data, status, isFetching, ... }
   ['employees', 3] → single employee
```

---

## Setup

```bash
npm install @tanstack/react-query
```

```jsx
// src/main.jsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60, // 1 min — data considered fresh
      retry: 1,
    },
  },
});

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </StrictMode>
);
```

Optional devtools:

```bash
npm install -D @tanstack/react-query-devtools
```

```jsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
// inside App
<ReactQueryDevtools initialIsOpen={false} />
```

---

## useQuery — Fetching & Caching

### Basic Usage

```jsx
import { useQuery } from '@tanstack/react-query';
import { fetchEmployees } from '../data/fetchEmployees';

function EmployeeListPage() {
  const {
    data: employees = [],
    isLoading,
    isError,
    error,
    isFetching,
    refetch,
  } = useQuery({
    queryKey: ['employees'],
    queryFn: fetchEmployees,
  });

  if (isLoading) return <LoadingSpinner />;
  if (isError) return <ErrorMessage message={error.message} />;

  return (
    <>
      {isFetching && <span className="sync-indicator">Updating...</span>}
      <EmployeeList employees={employees} />
    </>
  );
}
```

### Query Lifecycle

```
useQuery called
      │
      ├── cache miss → fetch → loading → success → cached
      │
      ├── cache hit (fresh) → return cached data instantly
      │
      └── cache hit (stale) → return cached + background refetch
```

---

## Query Keys

Query keys uniquely identify cached data. **Structure matters.**

```javascript
['employees']                           // all employees
['employees', { department: 'HR' }]     // filtered list
['employees', employeeId]               // single employee — ['employees', 3]
['employees', employeeId, 'history']    // nested resource
```

### Rules

1. Keys are **arrays** — serializable
2. Include **all variables** the queryFn depends on
3. Keys drive cache separation and invalidation

```jsx
function useEmployeesByDepartment(department) {
  return useQuery({
    queryKey: ['employees', { department }],
    queryFn: () => fetchEmployees({ department }),
    enabled: department !== 'all', // skip query when "all"
  });
}
```

**Common mistake:** Same key for different filters → wrong cached data shown.

---

## Cache Behavior

```
Timeline — staleTime: 60s, cacheTime (gcTime): 5min

t=0    fetch → cache populated, status: fresh
t=30s  remount component → instant from cache, no fetch
t=70s  remount → stale → show cache + background refetch
t=5m   unused → garbage collected from cache
```

| Option | Meaning |
|--------|---------|
| `staleTime` | How long data is "fresh" (no auto refetch) |
| `gcTime` (was `cacheTime`) | How long inactive data stays in memory |
| `refetchOnWindowFocus` | Refetch when user returns to tab (default: true) |
| `refetchOnReconnect` | Refetch when network returns |

### Employee Dashboard Defaults

```javascript
// List page — can tolerate 1 min stale
useQuery({ queryKey: ['employees'], queryFn: fetchEmployees, staleTime: 60_000 });

// Employee detail — fresher data
useQuery({ queryKey: ['employees', id], queryFn: () => fetchEmployee(id), staleTime: 30_000 });
```

**Senior note:** Tune `staleTime` per resource. Dashboard lists: longer. Financial balances: shorter or zero.

---

## Background Refetching

User sees cached data immediately while fresh data loads silently.

```
User opens Employees page
         │
         ▼
   Cache has data? ──Yes──► Render list immediately
         │                        │
         │                        └── isFetching: true (subtle indicator)
         │
        No
         │
         └── isLoading: true → spinner → render
```

```jsx
{isFetching && !isLoading && (
  <span aria-live="polite">Syncing...</span>
)}
```

**Interview answer:** "Background refetch improves perceived performance. Users see stale-but-reasonable data while React Query fetches updates. `isLoading` is first load; `isFetching` is any in-flight request."

---

## useMutation — Create, Update, Delete

Mutations change server data. They don't cache the same way as queries — they **trigger side effects**.

```jsx
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { createEmployee, deleteEmployee } from '../data/fetchEmployees';

function AddEmployeeForm() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: createEmployee,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['employees'] });
    },
    onError: (error) => {
      // show toast or form error
    },
  });

  function handleSubmit(formData) {
    mutation.mutate(formData);
  }

  return (
    <EmployeeForm
      onSubmit={handleSubmit}
      isSubmitting={mutation.isPending}
      error={mutation.error?.message}
    />
  );
}
```

### Delete Mutation

```jsx
const deleteMutation = useMutation({
  mutationFn: deleteEmployee,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['employees'] });
  },
});

// In row
<button
  onClick={() => deleteMutation.mutate(employee.id)}
  disabled={deleteMutation.isPending}
>
  Delete
</button>
```

---

## Invalidating Queries

After a mutation, tell React Query cached data is stale.

```
User adds employee
       │
       ▼
POST /api/employees  (mutation)
       │
       ▼
onSuccess → invalidateQueries(['employees'])
       │
       ▼
Active useQuery(['employees']) refetches automatically
       │
       ▼
List updates with new employee
```

```jsx
// Broad — all employee queries
queryClient.invalidateQueries({ queryKey: ['employees'] });

// Specific employee detail after edit
queryClient.invalidateQueries({ queryKey: ['employees', id] });
```

### setQueryData — Manual Cache Update (Alternative)

Skip refetch by updating cache directly:

```jsx
onSuccess: (newEmployee) => {
  queryClient.setQueryData(['employees'], (old = []) => [...old, newEmployee]);
},
```

Use when API returns the created object and refetch is wasteful.

---

## Optimistic Updates

Update UI **before** server confirms — rollback on error.

```
User clicks Delete
       │
       ├── onMutate: remove from cache immediately (optimistic)
       │
       ├── API call in flight
       │
       ├── onSuccess: invalidate or keep optimistic state
       │
       └── onError: rollback to previous cache snapshot
```

```jsx
const deleteMutation = useMutation({
  mutationFn: deleteEmployee,

  onMutate: async (deletedId) => {
    await queryClient.cancelQueries({ queryKey: ['employees'] });

    const previous = queryClient.getQueryData(['employees']);

    queryClient.setQueryData(['employees'], (old = []) =>
      old.filter(emp => emp.id !== deletedId)
    );

    return { previous }; // context for rollback
  },

  onError: (_err, _id, context) => {
    queryClient.setQueryData(['employees'], context.previous);
  },

  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['employees'] });
  },
});
```

```
Optimistic flow:

  UI:  [Jane, John, Alice]
         │ delete John (optimistic)
         ▼
  UI:  [Jane, Alice]          ← instant
         │
         ├── API success → done
         └── API fail → rollback to [Jane, John, Alice] + error toast
```

**Senior note:** Optimistic updates improve UX but add complexity. Start with `invalidateQueries`; add optimistic when users feel latency.

---

## Loading & Error States

| Status | Meaning | UI Pattern |
|--------|---------|------------|
| `isLoading` | No cached data, first fetch | Full-page spinner |
| `isFetching` | Request in flight (may have cached data) | Subtle indicator |
| `isError` | Query failed | Error message + retry button |
| `isPending` | Mutation in flight | Disable submit button |
| `isSuccess` | Query succeeded | Render data |

```jsx
function EmployeeListPage() {
  const { data, isLoading, isError, error, refetch, isFetching } = useQuery({
    queryKey: ['employees'],
    queryFn: fetchEmployees,
  });

  if (isLoading) return <LoadingSpinner />;
  if (isError) {
    return (
      <ErrorMessage
        message={error.message}
        onRetry={refetch}
      />
    );
  }

  return (
    <div>
      {isFetching && <SyncBadge />}
      <EmployeeList employees={data} />
    </div>
  );
}
```

---

## Employee Dashboard — Full Integration Pattern

### Recommended Split

```
Server state (React Query):
  - employees list
  - single employee
  - create / update / delete mutations

Client state (useState / URL):
  - search query (instant filter on cached data)
  - sort field / order
  - pagination page
  - modal open
  - form draft fields
```

### Combined Example — Search on Cached Data

```jsx
function EmployeeDashboard() {
  const [search, setSearch] = useState('');
  const [department, setDepartment] = useState('all');

  const { data: employees = [], isLoading, isError } = useQuery({
    queryKey: ['employees'],
    queryFn: fetchEmployees,
  });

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

  // ... render SearchBar, DepartmentFilter, EmployeeList(filtered)
}
```

**Why not query key for search?** Client-side filter on small/medium lists is instant. Server-side search needs `queryKey: ['employees', { search }]` when dataset is large.

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                    EmployeeDashboard                          │
├────────────────────────────┬─────────────────────────────────┤
│   React Query (server)     │   useState (client)             │
│   useQuery(['employees'])  │   search, department, sort, page│
│         │                  │         │                       │
│         ▼                  │         ▼                       │
│   employees[]              │   useMemo → filtered → sorted   │
│         │                  │              │                  │
│         └──────────┬───────┴──────────────┘                  │
│                    ▼                                          │
│              EmployeeList                                     │
│                    │                                          │
│   useMutation ─────┴──► invalidateQueries on success         │
└──────────────────────────────────────────────────────────────┘
```

---

## React Query vs Redux

| | React Query | Redux Toolkit |
|---|-------------|---------------|
| **Purpose** | Server/async state | Client app state |
| **Caching** | Built-in | Manual or RTK Query |
| **Refetch** | Built-in | Manual thunks |
| **DevTools** | React Query Devtools | Redux DevTools |
| **Boilerplate** | Low for fetch | Higher |
| **Employee list** | ✅ Primary choice | Overkill alone |
| **UI selections** | ❌ | ✅ |
| **Complex workflows** | Limited | ✅ |

**Combined pattern (production):**
```
React Query → employees from API
Redux or Context → theme, sidebar, wizard step, selected rows for bulk action
```

**Interview answer:** "Redux and React Query solve different problems. I use React Query for server state — caching, refetching, mutations. Redux for complex client state that multiple features share. They're complementary, not competing."

---

## React Query vs Context

| | Context | React Query |
|---|---------|-------------|
| Fetch + cache | Manual in useEffect | Built-in |
| Background refetch | Manual | Built-in |
| Deduping requests | Manual | Built-in |
| Theme / auth user | ✅ Good fit | ❌ Wrong tool |
| Employee API list | ❌ Painful at scale | ✅ Good fit |

**Don't replace React Query with Context + useEffect** for API data — you'll rebuild React Query poorly.

---

## Custom Hook Pattern

```jsx
// hooks/useEmployeesQuery.js
export function useEmployeesQuery(filters = {}) {
  return useQuery({
    queryKey: ['employees', filters],
    queryFn: () => fetchEmployees(filters),
  });
}

// hooks/useEmployeeMutations.js
export function useEmployeeMutations() {
  const queryClient = useQueryClient();

  const addEmployee = useMutation({
    mutationFn: createEmployee,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['employees'] }),
  });

  const deleteEmployee = useMutation({
    mutationFn: deleteEmployeeApi,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['employees'] }),
  });

  return { addEmployee, deleteEmployee };
}
```

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Missing filter in queryKey | Wrong cache returned | Include all params in key |
| Server state in Redux | Double source of truth | React Query for API data |
| No loading/error UI | Broken UX | Handle all query states |
| invalidateQueries too broad | Excessive refetches | Target specific keys |
| Optimistic update without rollback | UI lies on error | onMutate snapshot + onError restore |
| `enabled: false` forgotten | Unwanted fetch with bad id | `enabled: !!id` for detail pages |
| Client filter on 100k rows | Slow UI | Server-side search in queryKey |

---

## Practical Exercises

### Exercise 1 — Replace useEffect (30 min)
Refactor Phase 3 fetch to `useQuery(['employees'])`. Compare lines of code.

### Exercise 2 — Query Keys (20 min)
Add department filter that refetches from server. Key: `['employees', { department }]`.

### Exercise 3 — Mutations (30 min)
Implement add + delete with `invalidateQueries`.

### Exercise 4 — Optimistic Delete (45 min)
Add optimistic delete with rollback on MSW 500 response.

### Exercise 5 — Detail Page (25 min)
`useQuery(['employees', id])` with `enabled: !!id`.

### Exercise 6 — Interview Practice (15 min)
Explain server vs client state using the dashboard without notes.

---

## Interview Questions & Answers

### Q1: What is server state vs client state?

> Server state lives on the backend, is fetched asynchronously, can be stale, and is shared across users. Client state lives in the browser — UI toggles, form drafts, local selections. Different tools: React Query for server, useState/Context/Redux for client.

### Q2: Why not fetch with useEffect and useState?

> You can for simple cases, but you manually implement caching, deduping, refetch, loading/error states, retries, and cache invalidation. React Query standardizes this and reduces bugs.

### Q3: What is a query key?

> A serializable array identifying cached query data. Must include all variables the fetch depends on. Used for cache lookup and invalidation.

### Q4: staleTime vs gcTime?

> staleTime: how long cached data is considered fresh before background refetch. gcTime: how long unused cache entries stay in memory before garbage collection.

### Q5: How do you update the list after adding an employee?

> `useMutation` with `onSuccess` calling `queryClient.invalidateQueries({ queryKey: ['employees'] })`, or `setQueryData` to append directly.

### Q6: What are optimistic updates?

> Update the cache/UI before the server responds. If the mutation fails, rollback to the previous snapshot. Better perceived performance.

### Q7: React Query vs Redux?

> React Query manages server/async state with caching. Redux manages client application state. Use both when needed — not either/or.

### Q8: isLoading vs isFetching?

> isLoading: true only on first fetch with no cached data. isFetching: true whenever a request is in flight, including background refetches.

### Q9: When would you put search in the query key?

> When search is server-side (large datasets, DB queries). For small lists, filter client-side on cached query data.

### Q10: What does invalidateQueries do?

> Marks matching cached queries as stale and triggers refetch for active observers. Keeps UI in sync after mutations.

---

## Related Docs

- [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) — useEffect fetch you replace with useQuery
- [REDUX_GUIDE.md](./REDUX_GUIDE.md) — client state + RTK vs React Query
- [REACT_TESTING_GUIDE.md](./REACT_TESTING_GUIDE.md) — testing with QueryClientProvider
- [NEXTJS_BRIDGE.md](./NEXTJS_BRIDGE.md) — Server Components change the fetch story
