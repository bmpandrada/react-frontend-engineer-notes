# Next.js Bridge — From React SPA to App Router

You've built the Employee Management Dashboard as a **React SPA** with Vite. Next.js adds **server rendering, file-based routing, and built-in data fetching**. This guide maps what you already know to Next.js App Router concepts — the bridge before your Udemy Next.js modules.

---

## React SPA vs Next.js

```
┌─────────────────────────────────────────────────────────────────┐
│                     REACT SPA (Vite)                             │
├─────────────────────────────────────────────────────────────────┤
│  Browser downloads index.html + JS bundle                        │
│  React mounts entire app client-side                             │
│  React Router handles URL → component                            │
│  fetch in useEffect / React Query on client                      │
│  Deploy: static files to CDN (Vercel, Netlify)                   │
└─────────────────────────────────────────────────────────────────┘

                              ▼ transition ▼

┌─────────────────────────────────────────────────────────────────┐
│                     NEXT.JS (App Router)                         │
├─────────────────────────────────────────────────────────────────┤
│  Server can render HTML before sending to browser                │
│  File system defines routes (app/employees/page.jsx)             │
│  Server Components fetch on server — no useEffect needed         │
│  Client Components for interactivity ('use client')              │
│  Deploy: Vercel (optimized), Node, static export                 │
└─────────────────────────────────────────────────────────────────┘
```

| Concern | React SPA | Next.js App Router |
|---------|-----------|-------------------|
| Routing | React Router config | File-based `app/` folder |
| First paint | Empty → JS → render | Server HTML can arrive first |
| Data fetch | Client (useEffect, RQ) | Server Components, Server Actions |
| SEO | Needs SSR library or pre-render | Built-in SSR/SSG |
| API | Separate backend or json-server | Route Handlers in same project |
| Bundle | Entire app to client | Server Components stay on server |

**Senior note:** Next.js is not "React but harder." It's React with **opinions about routing, rendering, and data location**. Your component skills transfer directly.

---

## React Router vs App Router

### React Router (Employee Dashboard SPA)

```jsx
<Routes>
  <Route element={<Layout />}>
    <Route index element={<EmployeeListPage />} />
    <Route path="employees/new" element={<EmployeeFormPage />} />
    <Route path="employees/:id" element={<EmployeeDetailPage />} />
    <Route path="employees/:id/edit" element={<EmployeeFormPage />} />
  </Route>
</Routes>
```

### Next.js App Router (Equivalent)

```
app/
├── layout.jsx              → Layout (wraps all pages)
├── page.jsx                → / (home / dashboard)
├── loading.jsx             → loading UI for segment
├── error.jsx               → error boundary for segment
├── employees/
│   ├── page.jsx            → /employees
│   ├── new/
│   │   └── page.jsx        → /employees/new
│   └── [id]/
│       ├── page.jsx        → /employees/3
│       └── edit/
│           └── page.jsx    → /employees/3/edit
└── not-found.jsx           → 404
```

```
URL Match Flow (App Router):

/employees/3/edit
      │
      ▼
app/layout.jsx          (root shell)
      │
      ▼
app/employees/layout.jsx (optional nested layout)
      │
      ▼
app/employees/[id]/edit/page.jsx
```

| React Router | App Router |
|--------------|------------|
| `<Route path="employees/:id">` | `app/employees/[id]/page.jsx` |
| `<Outlet />` | `{children}` in layout.jsx |
| `useParams()` | `params` prop or `useParams()` in Client Component |
| `useSearchParams()` | `searchParams` prop (Server) or `useSearchParams()` (Client) |
| `<Navigate to="/login" />` | `redirect('/login')` from `next/navigation` |
| `<Link to="...">` | `<Link href="...">` from `next/link` |

---

## Client Components vs Server Components

The **biggest App Router concept**. Default in Next.js 13+ App Router: components are **Server Components** unless marked otherwise.

```
┌─────────────────────────────────────────────────────────────────┐
│                    SERVER COMPONENT                              │
│  Default — no 'use client'                                       │
├─────────────────────────────────────────────────────────────────┤
│  ✅ async/await fetch directly in component                      │
│  ✅ Access backend, DB, secrets (never exposed to browser)       │
│  ✅ Zero JS sent to client for this component                    │
│  ❌ No useState, useEffect, event handlers                       │
│  ❌ No browser APIs (window, localStorage)                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CLIENT COMPONENT                              │
│  Top of file: 'use client'                                       │
├─────────────────────────────────────────────────────────────────┤
│  ✅ useState, useEffect, all hooks                               │
│  ✅ onClick, onChange, browser APIs                              │
│  ✅ Context, Redux, React Query hooks                            │
│  ❌ Cannot be async function components                          │
│  ❌ Cannot import server-only modules                            │
└─────────────────────────────────────────────────────────────────┘
```

### Employee Dashboard Split

```
app/employees/page.jsx          (Server) — fetch list, render table shell
    │
    └── <EmployeeTableClient />  (Client) — sort, delete buttons, search input
            │
            └── <DeleteButton />  (Client) — onClick + useMutation
```

```jsx
// app/employees/page.jsx — Server Component
import { fetchEmployees } from '@/lib/api';
import EmployeeTableClient from './EmployeeTableClient';

export default async function EmployeesPage() {
  const employees = await fetchEmployees(); // runs on server

  return (
    <div>
      <h1>Employees</h1>
      <EmployeeTableClient initialEmployees={employees} />
    </div>
  );
}
```

```jsx
// app/employees/EmployeeTableClient.jsx
'use client';

import { useState, useMemo } from 'react';

export default function EmployeeTableClient({ initialEmployees }) {
  const [search, setSearch] = useState('');

  const filtered = useMemo(
    () => initialEmployees.filter(e =>
      e.name.toLowerCase().includes(search.toLowerCase())
    ),
    [initialEmployees, search]
  );

  return (
    <>
      <input value={search} onChange={e => setSearch(e.target.value)} />
      <table>{/* render filtered rows */}</table>
    </>
  );
}
```

**Rule:** Server fetches and renders static structure. Client handles interactivity. Push `'use client'` as **deep** as possible — keeps bundles small.

---

## Layouts

Next.js layouts persist across navigations and don't re-mount.

```jsx
// app/layout.jsx — Root layout (required)
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Header />
        {children}
        <Footer />
      </body>
    </html>
  );
}
```

```jsx
// app/employees/layout.jsx — Nested layout
export default function EmployeesLayout({ children }) {
  return (
    <div className="employees-section">
      <nav>
        <Link href="/employees">All</Link>
        <Link href="/employees/new">Add</Link>
      </nav>
      {children}
    </div>
  );
}
```

```
Navigation: /employees → /employees/3

Root Layout        ── persists ──
Employees Layout   ── persists ──
page.jsx           ── swaps only this ──
```

Compare to React Router: `<Layout><Outlet /></Layout>` — same idea, file-based.

---

## Loading UI

```jsx
// app/employees/loading.jsx
export default function Loading() {
  return <div className="spinner">Loading employees...</div>;
}
```

Automatically wraps `page.jsx` in `<Suspense>`. Shows while Server Component async work completes.

```
Request /employees
      │
      ▼
loading.jsx shown (instant shell)
      │
      ▼
page.jsx async fetch completes
      │
      ▼
page.jsx content replaces loading
```

**React equivalent:** `{isLoading && <Spinner />}` with useQuery or useEffect — but Loading UI is **declarative at the route level**.

---

## Error UI

```jsx
// app/employees/error.jsx
'use client'; // Error boundaries must be Client Components

export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Failed to load employees</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

Catches errors in `page.jsx` and child Server/Client Components in that segment.

Compare to: React Error Boundary class component — Next.js makes it file-based per route.

---

## Dynamic Routes

```
app/employees/[id]/page.jsx     → /employees/1, /employees/42
app/departments/[slug]/page.jsx → /departments/engineering
```

```jsx
// Server Component — params passed as prop
export default async function EmployeeDetailPage({ params }) {
  const { id } = await params; // Next.js 15+: params is a Promise
  const employee = await fetchEmployee(id);

  if (!employee) notFound();

  return (
    <div>
      <h1>{employee.name}</h1>
      <p>{employee.department}</p>
      <Link href={`/employees/${id}/edit`}>Edit</Link>
    </div>
  );
}
```

### Catch-All & Optional Catch-All

```
app/docs/[...slug]/page.jsx     → /docs/a, /docs/a/b/c
app/shop/[[...slug]]/page.jsx   → /shop OR /shop/category/item
```

---

## Data Fetching

### Pattern 1 — Server Component Fetch (Preferred for initial data)

```jsx
// lib/api.js
export async function fetchEmployees() {
  const res = await fetch(`${process.env.API_URL}/employees`, {
    next: { revalidate: 60 }, // ISR — revalidate every 60 seconds
  });
  if (!res.ok) throw new Error('Failed to fetch');
  return res.json();
}

// app/employees/page.jsx
export default async function EmployeesPage() {
  const employees = await fetchEmployees();
  return <EmployeeTableClient initialEmployees={employees} />;
}
```

No useEffect. No loading state in component (use `loading.jsx` instead). Fetch runs on server.

### Pattern 2 — Client Fetch (React Query)

Use when you need polling, optimistic updates, or heavy client interactivity:

```jsx
'use client';
import { useQuery } from '@tanstack/react-query';

export default function EmployeeListClient() {
  const { data, isLoading } = useQuery({
    queryKey: ['employees'],
    queryFn: () => fetch('/api/employees').then(r => r.json()),
  });
  // ...
}
```

### Pattern 3 — Parallel Fetching

```jsx
export default async function DashboardPage() {
  const [employees, departments] = await Promise.all([
    fetchEmployees(),
    fetchDepartments(),
  ]);
  return <Dashboard employees={employees} departments={departments} />;
}
```

```
Server Component render:

  fetchEmployees()  ──┐
                      ├── Promise.all → render
  fetchDepartments() ─┘
```

---

## Server Actions

Functions that run on the server, callable from Client Components — replace many POST API routes for forms.

```jsx
// app/employees/actions.js
'use server';

import { revalidatePath } from 'next/cache';

export async function createEmployee(formData) {
  const name = formData.get('name');
  const email = formData.get('email');

  await db.employees.create({ name, email });

  revalidatePath('/employees'); // refresh cached page data
}
```

```jsx
// app/employees/new/page.jsx
import { createEmployee } from '../actions';

export default function NewEmployeePage() {
  return (
    <form action={createEmployee}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit">Save</button>
    </form>
  );
}
```

```
User submits form
      │
      ▼
Server Action runs on server (not exposed as REST endpoint)
      │
      ▼
Database updated
      │
      ▼
revalidatePath('/employees')
      │
      ▼
Next navigation to /employees shows fresh data
```

**React equivalent:** Form submit → `fetch POST /api/employees` → invalidate React Query cache.

---

## Route Handlers (API Routes)

Create REST endpoints inside Next.js — your backend-for-frontend.

```jsx
// app/api/employees/route.js
import { NextResponse } from 'next/server';

export async function GET() {
  const employees = await db.employees.findAll();
  return NextResponse.json(employees);
}

export async function POST(request) {
  const body = await request.json();
  const employee = await db.employees.create(body);
  return NextResponse.json(employee, { status: 201 });
}
```

```jsx
// app/api/employees/[id]/route.js
export async function DELETE(_request, { params }) {
  const { id } = await params;
  await db.employees.delete(id);
  return NextResponse.json({ id });
}
```

```
Client Component                    Route Handler
      │                                  │
      │  fetch('/api/employees')         │
      └────────────────────────────────► │
                                           ▼
                                      Database
```

Use Route Handlers when you need a public API, webhooks, or client-side fetch/React Query integration.

---

## Middleware

Runs **before** a request completes — at the edge, before pages render.

```jsx
// middleware.js (project root)
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('auth-token');
  const isAuthPage = request.nextUrl.pathname.startsWith('/login');

  if (!token && request.nextUrl.pathname.startsWith('/employees')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  if (token && isAuthPage) {
    return NextResponse.redirect(new URL('/employees', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/employees/:path*', '/login'],
};
```

```
Incoming request /employees/new
         │
         ▼
    middleware.js
         │
         ├── no auth cookie → redirect /login
         │
         └── auth ok → continue to page
```

**React SPA equivalent:** `<ProtectedRoute>` wrapper — but middleware runs on server/edge before any JS loads.

---

## Rendering Strategies — SSR, SSG, ISR

```
┌──────────┬────────────────────────────────────────────────────────┐
│ Strategy │ Description                                            │
├──────────┼────────────────────────────────────────────────────────┤
│ SSR      │ Server renders HTML per request — always fresh         │
│          │ export const dynamic = 'force-dynamic'                 │
├──────────┼────────────────────────────────────────────────────────┤
│ SSG      │ HTML generated at build time — static, fast CDN         │
│          │ export const dynamic = 'force-static'                    │
├──────────┼────────────────────────────────────────────────────────┤
│ ISR      │ Static + revalidate on interval or on-demand           │
│          │ fetch(url, { next: { revalidate: 60 } })               │
└──────────┴────────────────────────────────────────────────────────┘
```

### Employee Dashboard Examples

| Page | Strategy | Why |
|------|----------|-----|
| `/employees` public list | ISR 60s | Mostly stable, fast CDN, periodic refresh |
| `/employees/[id]` | SSR or ISR | Detail may change; SEO useful |
| `/employees/new` form | SSR (dynamic) | Auth-gated, always fresh session |
| Admin analytics | SSR | Real-time, user-specific |

```
SSG/ISR timeline:

Build time ──► HTML for /employees generated
                    │
t=0 to t=60s ──► Serve cached HTML (fast)
                    │
t=60s ──► Next request triggers background regeneration
                    │
              New HTML replaces cache
```

**React SPA:** Everything is CSR (client-side render) unless you add SSR separately. Next.js makes the choice per-page.

---

## Caching in Next.js App Router

Next.js 15 aggressively caches — understand the layers:

```
┌─────────────────────────────────────────────────────────────────┐
│                     CACHING LAYERS                               │
├─────────────────────────────────────────────────────────────────┤
│  Request Memoization  │ Same fetch in one render → deduped       │
│  Data Cache           │ fetch() results persisted across requests│
│  Full Route Cache     │ HTML + RSC payload at build/revalidate   │
│  Router Cache         │ Client-side prefetched route segments    │
└─────────────────────────────────────────────────────────────────┘
```

```jsx
// Opt out of cache — always fresh
fetch(url, { cache: 'no-store' });

// ISR — revalidate every 60 seconds
fetch(url, { next: { revalidate: 60 } });

// Tag-based revalidation
fetch(url, { next: { tags: ['employees'] } });
// Later: revalidateTag('employees') in Server Action
```

**Compare to React Query:** Both cache server data. Next.js cache is server-side for RSC fetches. React Query is client-side for Client Components. Use both in hybrid apps.

---

## Authentication Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                  COMMON AUTH PATTERNS                            │
├─────────────────────────────┬───────────────────────────────────┤
│ Middleware + cookies        │ Protect routes before render      │
│ Server Component session    │ Read cookie, fetch user on server │
│ Client Context              │ User UI state after hydration     │
│ Server Actions              │ Mutations with auth check on srv  │
│ Route Handlers              │ API with JWT/session validation   │
└─────────────────────────────┴───────────────────────────────────┘
```

```jsx
// lib/auth.js — server-only
import { cookies } from 'next/headers';

export async function getSession() {
  const token = (await cookies()).get('session')?.value;
  if (!token) return null;
  return verifyToken(token);
}

// app/employees/page.jsx
export default async function EmployeesPage() {
  const session = await getSession();
  if (!session) redirect('/login');
  // ...
}
```

**Libraries:** NextAuth.js (Auth.js), Clerk, Supabase Auth — all integrate with App Router.

**React SPA equivalent:** Context auth + ProtectedRoute. Next.js adds server-side verification before HTML is sent.

---

## Deployment Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT OPTIONS                            │
├──────────────────┬──────────────────────────────────────────────┤
│ Vercel           │ Zero-config, ISR, edge middleware (default)  │
│ Node server      │ `next start` after `next build`              │
│ Docker           │ Containerized Node deployment                │
│ Static export    │ `output: 'export'` — no SSR (like SPA)       │
└──────────────────┴──────────────────────────────────────────────┘
```

### React SPA Deploy
```
npm run build → dist/ → upload to CDN
Configure: all routes → index.html
```

### Next.js Deploy (Vercel)
```
git push → automatic build
ISR/SSR run on serverless functions
Middleware runs at edge
Environment variables in dashboard
```

---

## React Knowledge → Equivalent Next.js Knowledge

The core bridge section. Study this table before starting Next.js modules.

| React SPA (Employee Dashboard) | Next.js App Router Equivalent |
|-------------------------------|-------------------------------|
| `useEffect` + fetch on mount | `async` Server Component fetch |
| React Query `useQuery` | Server fetch + cache OR Client `useQuery` for interactive data |
| React Query `useMutation` | Server Actions + `revalidatePath` / `revalidateTag` |
| `useState` for UI | `'use client'` + `useState` (same API) |
| React Router `<Routes>` | `app/` folder file structure |
| React Router `<Link to>` | `<Link href>` from `next/link` |
| React Router `useParams()` | `params` prop in Server Component |
| React Router `useSearchParams()` | `searchParams` prop in Server Component |
| React Router `<Navigate>` | `redirect()` from `next/navigation` |
| React Router nested `<Outlet>` | Nested `layout.jsx` + `{children}` |
| Context API | Context in Client Components only |
| Redux Toolkit | Same in Client Components — not in Server Components |
| Protected Route wrapper | `middleware.js` + server session check |
| json-server / Express API | Route Handlers `app/api/.../route.js` |
| Form POST to API | Server Actions `'use server'` |
| Loading spinner in component | `loading.jsx` at route segment |
| Error Boundary class | `error.jsx` at route segment |
| `React.lazy` + Suspense | `loading.jsx` + dynamic imports |
| Vite build → static CDN | `next build` → SSR/SSG/ISR on Vercel |
| SEO with react-helmet | Metadata API `export const metadata = {}` |
| `.env` in Vite (`VITE_`) | `.env.local` (`NEXT_PUBLIC_` for client) |

### Concept Flow Diagrams

```
useEffect Fetch                    Server Component Fetch
─────────────────                  ──────────────────────

Component mounts                   Request hits server
      │                                  │
      ▼                                  ▼
useEffect runs                     async page() runs
      │                                  │
      ▼                                  ▼
fetch (client)                     fetch (server)
      │                                  │
      ▼                                  ▼
setState → re-render               HTML with data sent
      │                                  │
      ▼                                  ▼
Show list                          Hydrate Client Components
```

```
React Router                       App Router
────────────                       ──────────

<Routes>                           app/
  <Route path="/employees">          employees/
    <ListPage />                       page.jsx
  </Route>                           [id]/
</Routes>                              page.jsx

Config in JSX                      Convention in filesystem
Client-side match                  Server knows route at build/request
```

```
Context                            Context + Server Components
───────                            ───────────────────────────

<Provider>                         Server: fetch user from cookie
  {children}                             │
</Provider>                              ▼
                                   Pass user as prop to Client
All client-side                          │
                                   <UserProvider initialUser={user}>
                                     {children}
                                   </UserProvider>
```

---

## Migrating Employee Dashboard — Step-by-Step

```
Phase A: Create Next.js app
  npx create-next-app@latest employee-dashboard-next

Phase B: File structure
  app/employees/page.jsx        ← list
  app/employees/[id]/page.jsx   ← detail
  app/employees/new/page.jsx    ← add form

Phase C: Server fetch list
  Replace useEffect with async Server Component

Phase D: Extract Client Components
  SearchBar, DeleteButton, SortControls → 'use client'

Phase E: Server Actions
  createEmployee, deleteEmployee + revalidatePath

Phase F: Middleware
  Protect /employees/* routes

Phase G: React Query (optional)
  Client-side mutations with optimistic UI
```

---

## Project Structure Comparison

```
Vite SPA:                          Next.js App Router:

src/                               app/
├── App.jsx                        ├── layout.jsx
├── main.jsx                       ├── page.jsx
├── components/                    ├── loading.jsx
├── pages/ (optional)              ├── error.jsx
├── hooks/                         ├── employees/
├── context/                       │   ├── page.jsx
├── store/                         │   ├── layout.jsx
└── data/                          │   ├── [id]/page.jsx
                                   │   └── new/page.jsx
                                   ├── api/employees/route.js
                                   components/  (shared)
                                   lib/         (server + client utils)
```

---

## Common Migration Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| `'use client'` on everything | Large JS bundle, no server fetch | Server by default; client at leaves |
| useEffect fetch in Server Component | Invalid — no hooks in Server | async/await fetch directly |
| useState in Server Component | Syntax error | Move to Client Component |
| Import server DB into Client | Bundle leak / error | Pass data as props from Server |
| Forget `revalidatePath` after mutation | Stale cached page | Call after Server Action |
| Assume React Router knowledge transfers 1:1 | Missing loading/error/layout files | Learn file conventions |
| `NEXT_PUBLIC_` on secrets | Exposed to browser | Server-only env vars without prefix |

---

## Practical Exercises

### Exercise 1 — Map Routes (20 min)
Draw the `app/` folder for all Employee Dashboard URLs. Compare to React Router config.

### Exercise 2 — Server vs Client (30 min)
List every component in the dashboard as Server or Client. Justify each.

### Exercise 3 — Server Fetch (45 min)
Rewrite Phase 3 `useEffect` fetch as an async Server Component + `loading.jsx`.

### Exercise 4 — Server Action (45 min)
Replace Add Employee POST with a Server Action + `revalidatePath`.

### Exercise 5 — Middleware (30 min)
Write middleware that redirects unauthenticated users from `/employees/*`.

### Exercise 6 — Interview Drill (30 min)
Answer 10 questions from the list below without notes.

---

## 30 Next.js Interview Questions & Answers

### Fundamentals

**Q1: What is Next.js and how does it differ from React?**

> React is a UI library. Next.js is a React framework adding file-based routing, server rendering, API routes, and built-in optimizations. React alone doesn't prescribe routing or data fetching; Next.js does.

**Q2: What is the App Router?**

> The Next.js 13+ routing system using the `app/` directory. Supports Server Components, layouts, loading/error files, and nested routes by filesystem convention.

**Q3: What is the difference between Pages Router and App Router?**

> Pages Router (`pages/`) is the older system — components are client by default, data via `getServerSideProps`/`getStaticProps`. App Router (`app/`) defaults to Server Components with `layout.jsx`, `loading.jsx`, and modern caching.

**Q4: What is a Server Component?**

> A React component that renders on the server. Can be async, fetch data directly, and doesn't ship JS to the client. Cannot use hooks or event handlers.

**Q5: What is a Client Component?**

> Marked with `'use client'`. Runs in the browser with full hook and event support. Used for interactivity.

**Q6: When do you add 'use client'?**

> When the component needs useState, useEffect, event handlers, browser APIs, or client-only libraries. Push it to the leaf nodes of the tree.

---

### Routing & Navigation

**Q7: How do dynamic routes work in App Router?**

> Folder names in brackets: `[id]` matches one segment, `[...slug]` matches multiple. Access via `params` prop in page/layout or `useParams()` in Client Components.

**Q8: What is the purpose of layout.jsx?**

> Shared UI that wraps child routes. Persists across navigation within the segment without re-mounting. Replaces persistent React Router layout + Outlet.

**Q9: loading.jsx vs error.jsx?**

> `loading.jsx` shows Suspense fallback while async Server Components load. `error.jsx` is an error boundary for runtime errors in that route segment — must be a Client Component.

**Q10: How do you navigate programmatically?**

> `import { redirect } from 'next/navigation'` in Server Components/Actions. `import { useRouter } from 'next/navigation'` → `router.push('/employees')` in Client Components.

**Q11: How do you read search params?**

> Server Component: `searchParams` prop on page. Client: `useSearchParams()` from `next/navigation`.

---

### Data Fetching & Mutations

**Q12: How do you fetch data in App Router?**

> Preferred: async Server Component with `await fetch()` or direct DB access. Alternative: Client Component with React Query calling Route Handlers.

**Q13: What replaces getServerSideProps?**

> Async Server Components. Fetch directly in `page.jsx`. Use `export const dynamic = 'force-dynamic'` for per-request rendering.

**Q14: What replaces getStaticProps?**

> Server Component fetch at build time with default caching, or `export const dynamic = 'force-static'`.

**Q15: What is ISR?**

> Incremental Static Regeneration — serve cached static HTML, regenerate in background after `revalidate` interval. `fetch(url, { next: { revalidate: 60 } })`.

**Q16: What is a Server Action?**

> A function marked `'use server'` callable from forms or Client Components. Runs on server, handles mutations, can call `revalidatePath` to refresh cached data.

**Q17: Server Actions vs Route Handlers?**

> Server Actions: form mutations, typed function calls, integrated with revalidation. Route Handlers: REST API endpoints for external clients, webhooks, or client fetch/React Query.

**Q18: What is revalidatePath vs revalidateTag?**

> `revalidatePath('/employees')` invalidates cache for a specific route. `revalidateTag('employees')` invalidates all fetches tagged with that label — more granular for shared data.

---

### Caching & Performance

**Q19: How does Next.js cache fetch requests?**

> By default, `fetch` in Server Components uses Data Cache. Options: `cache: 'no-store'` (SSR), `next: { revalidate: N }` (ISR), `next: { tags: [] }` (on-demand).

**Q20: What is the Router Cache?**

> Client-side cache of visited route segments. Prefetched links load instantly. Distinct from server Data Cache.

**Q21: How do you opt out of caching entirely?**

> `export const dynamic = 'force-dynamic'` on page, or `fetch(url, { cache: 'no-store' })`, or `export const revalidate = 0`.

---

### Middleware & Auth

**Q22: What is Next.js middleware?**

> Code running before request completes — at the edge. Used for auth redirects, geo routing, A/B tests. Defined in `middleware.js` at project root with `matcher` config.

**Q23: How do you protect routes in Next.js?**

> Middleware checks session cookie and redirects. Additionally verify session in Server Components before rendering sensitive data — middleware alone isn't sufficient for data security.

**Q24: Can you use Context for auth in Server Components?**

> No. Context is Client-only. Read cookies/session on server, pass user as props to Client Providers.

---

### Architecture & Comparison

**Q25: Next.js vs React SPA — when choose which?**

> SPA: internal tools, simple hosting, no SEO needs. Next.js: SEO, fast first paint, server data access, public-facing apps, full-stack in one repo.

**Q26: Can you use Redux in Next.js?**

> Yes, in Client Components with a Provider wrapper. Server Components cannot use Redux. Prefer server fetch + client UI state split.

**Q27: React Query with Next.js?**

> Common hybrid: Server Components for initial data, React Query in Client Components for polling, optimistic mutations, and client-side refetch.

**Q28: What is metadata API?**

> Export `metadata` object or `generateMetadata` function from page/layout for SEO title, description, Open Graph — replaces react-helmet.

```jsx
export const metadata = {
  title: 'Employees | Company Dashboard',
  description: 'Manage company employees',
};
```

---

### Deployment & Production

**Q29: How do you deploy Next.js?**

> Vercel (recommended, zero-config), or `next build && next start` on Node, or Docker. Static export (`output: 'export'`) for pure static sites without SSR.

**Q30: What environment variables are exposed to the browser?**

> Only variables prefixed with `NEXT_PUBLIC_`. All others are server-only. Never expose DB credentials or API secrets with `NEXT_PUBLIC_`.

---

## Before You Start Next.js — Readiness Checklist

- [ ] Built Employee Dashboard Phases 1–4 minimum (components, state, effects, hooks)
- [ ] Understand server vs client state ([REACT_QUERY_GUIDE.md](./REACT_QUERY_GUIDE.md))
- [ ] Can explain React Router routes, params, search params
- [ ] Can draw useEffect fetch lifecycle ([LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md))
- [ ] Know when Context/Redux vs server cache apply
- [ ] Read this bridge doc's mapping table twice

---

## Related Docs

| Topic | Document |
|-------|----------|
| React Router (SPA) | [REACT_ROUTER_GUIDE.md](./REACT_ROUTER_GUIDE.md) |
| Server state / React Query | [REACT_QUERY_GUIDE.md](./REACT_QUERY_GUIDE.md) |
| Testing | [REACT_TESTING_GUIDE.md](./REACT_TESTING_GUIDE.md) |
| React interview prep | [INTERVIEW_PREP.md](INTERVIEW_PREP.md) |
| Redux client state | [REDUX_GUIDE.md](./REDUX_GUIDE.md) |
| Build the SPA first | [STUDY_PLAN.md](./STUDY_PLAN.md) |

You already know React. Next.js is where your components meet the server — same JSX, new superpowers.
