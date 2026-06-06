# Interview Prep — React Developer Guide

A structured preparation guide for **React Developer** interviews. Use alongside the Employee Management Dashboard project — build the app, then use this doc to practice explaining your decisions out loud.

---

## How to Use This Guide

```
Week 1: Build Phases 1–4 (STUDY_PLAN.md)
Week 2: Build Phases 5–8 + read REACT_* guides
Week 3: Practice answers below out loud (30 min/day)
Day before interview: Review "Quick Fire" + whiteboard flows
```

**Method:** For each question, answer in **30–60 seconds** first (screening), then expand to **2–3 minutes** (technical round).

---

## Quick-Fire Round (60-Second Answers)

| Question | One-Line Answer |
|----------|-----------------|
| What is React? | A library for building UIs with components; updates via Virtual DOM reconciliation |
| Props vs state? | Props come from parent (read-only); state is internal and mutable via setters |
| Why keys in lists? | Stable identity for reconciliation — avoid wrong DOM reuse |
| useEffect deps? | Controls when effect re-runs; `[]` = mount, `[x]` = when x changes |
| Context vs Redux? | Context passes data; Redux manages complex global state with DevTools/middleware |
| Controlled input? | Value controlled by React state, not DOM alone |
| Virtual DOM? | JS representation of UI; enables efficient diffing and declarative updates |
| React.memo? | Skip re-render if props shallowly equal |
| Custom hook? | Reusable stateful logic with `use` prefix |
| Strict Mode? | Dev-only double render to expose impure side effects |

---

## Section 1: React Fundamentals

### Q: What is the difference between React Element, Component, and Component Instance?

**Answer:**
- **Element** — Plain object describing what to render (`{ type, props }`). Created by JSX.
- **Component** — Function or class that returns elements. `EmployeeRow` is a component.
- **Instance** — Internal Fiber node when React mounts a component. You rarely touch this directly.

**Example:** `<EmployeeRow employee={emp} />` creates an element referencing the `EmployeeRow` component. React creates an instance when it renders.

---

### Q: What is one-way data flow?

**Answer:**
Data flows **parent → child** via props. Events flow **child → parent** via callbacks. The child never mutates props. This makes data flow predictable and easier to debug.

```
App (employees) ──props──► EmployeeList ──props──► EmployeeRow
App ◄──onDelete(id)──────── EmployeeList ◄──────── EmployeeRow
```

---

### Q: What is JSX?

**Answer:**
JSX is syntax sugar for `React.createElement`. It looks like HTML but is JavaScript. Expressions go in `{}`. It must have one root element or a Fragment.

```jsx
// These are equivalent:
<tr><td>{employee.name}</td></tr>
React.createElement('tr', null,
  React.createElement('td', null, employee.name)
);
```

---

### Q: Why can't you use `if` statements inside JSX directly?

**Answer:**
JSX `{}` accepts **expressions**, not statements. Use ternary, `&&`, or compute the value before return.

```jsx
// ❌ if inside JSX
{ if (loading) return <Spinner /> }

// ✅
{loading ? <Spinner /> : <EmployeeList employees={data} />}
{loading && <Spinner />}
```

---

## Section 2: State & Hooks

### Q: Explain useState. What happens when you call the setter?

**Answer:**
`useState` returns `[value, setter]`. Calling the setter schedules a re-render with the new value. Updates are batched in React 18. Use functional form `setState(prev => ...)` when new state depends on old state.

**Common mistake:** Mutating objects/arrays in place — React won't detect the change.

---

### Q: Explain useEffect. What are the dependency array options?

**Answer:**

| Deps | Behavior |
|------|----------|
| Omitted | Runs after every render (rarely intended) |
| `[]` | Runs once on mount |
| `[a, b]` | Runs on mount + when `a` or `b` change |
| Cleanup | Return function — runs before re-run and on unmount |

**Don't use effect for:** deriving filtered lists from props/state — compute in render.

---

### Q: useRef vs useState?

**Answer:**

| | useState | useRef |
|---|----------|--------|
| Triggers re-render | Yes | No |
| Use for | UI-affecting data | DOM access, timers, mutable values that don't affect UI |
| Example | `employees` list | `inputRef.focus()`, previous value storage |

---

### Q: What are the Rules of Hooks?

**Answer:**
1. Only call hooks at the **top level** — not in loops, conditions, or nested functions
2. Only call hooks from **React functions** — components or custom hooks

**Why:** React relies on call order to associate state with the correct hook instance.

---

### Q: useReducer vs useState?

**Answer:**
`useState` for simple independent values. `useReducer` when state transitions are complex, interdependent, or you want action-based updates testable in isolation. Same pattern as Redux reducer, local to component or context.

---

## Section 3: Rendering & Performance

> Full detail: [REACT_RENDERING_GUIDE.md](./REACT_RENDERING_GUIDE.md)

### Q: What causes a component to re-render?

**Answer:**
1. Own state change
2. Parent re-render (default — children re-render too)
3. Context value change for consumed context
4. External store update (Redux `useSelector`)

---

### Q: How do you optimize React performance?

**Answer (structured):**
1. **Fix architecture first** — colocate state, avoid unnecessary lifts
2. **Derive in render** — don't duplicate state
3. **Profile** — React DevTools Profiler
4. **Memoize intentionally** — `React.memo`, `useMemo`, `useCallback` on measured hotspots
5. **Code split** — `lazy()` + `Suspense` per route
6. **Virtualize** long lists (react-window) — for 1000+ rows

**Senior note:** "I'd profile before optimizing. Premature memoization adds complexity without guaranteed benefit."

---

### Q: useMemo vs useCallback vs React.memo?

**Answer:**
- **useMemo** — cache a **computed value**
- **useCallback** — cache a **function reference**
- **React.memo** — skip **component** re-render on same props

They work together: memoized child needs stable callback/object references from parent.

---

## Section 4: Patterns & Architecture

> Full detail: [REACT_PATTERNS.md](./REACT_PATTERNS.md)

### Q: How do you share state between sibling components?

**Answer:**
Lift state to the closest common parent. Pass data down via props, events up via callbacks. If drilling becomes painful across many levels, use Context. For large apps with complex async, consider Redux or React Query for server state.

---

### Q: What is prop drilling and how do you solve it?

**Answer:**
Prop drilling is passing props through many intermediate components that don't use them. Solutions:
1. **Composition** — pass `children` instead of props through middle layers
2. **Context** — for theme, auth, shared CRUD state
3. **Component consolidation** — maybe the tree is over-split
4. Don't jump to Redux for 3 levels of props — that's normal

---

### Q: Custom hooks vs HOCs?

**Answer:**
Custom hooks extract stateful logic without wrapper components. HOCs wrap components and can cause wrapper hell and naming collisions. Prefer hooks for new code; know HOCs for legacy codebases.

---

## Section 5: Context & Redux

> Full detail: [REDUX_GUIDE.md](./REDUX_GUIDE.md)

### Q: When would you use Context?

**Answer:**
When multiple distant components need the same moderately-changing data: theme, auth user, locale, or shared CRUD state in a medium app. Split contexts to limit re-renders. Not ideal for high-frequency updates across huge trees.

---

### Q: Redux vs Context — when which?

**Answer:**

| Context | Redux Toolkit |
|---------|---------------|
| Built into React | External library |
| Simple API | DevTools, middleware, thunks |
| Good for low-frequency global data | Good for complex client state + async |
| No built-in async pattern | createAsyncThunk |

**Combined answer:** "They're complementary. Context for dependency injection and simple shared state. Redux when I need predictable action flows, middleware, and DevTools at scale."

---

### Q: What is an async thunk?

**Answer:**
A Redux Toolkit function that performs async work (API call) and dispatches `pending`, `fulfilled`, and `rejected` actions automatically. Handles loading/error states in the reducer via `extraReducers`.

---

## Section 6: Routing

> Full detail: [REACT_ROUTER_GUIDE.md](./REACT_ROUTER_GUIDE.md)

### Q: How does client-side routing work?

**Answer:**
JavaScript intercepts URL changes via History API. React Router matches the path to a route config and renders the corresponding component without a full page reload. Server must rewrite all paths to `index.html` for SPAs.

---

### Q: Path params vs query params?

**Answer:**
- **Path params** (`/employees/:id`) — identify a resource; required for route match
- **Query params** (`?page=2&sort=name`) — filter, sort, pagination; optional and bookmarkable

---

## Section 7: Forms & Events

### Q: How do you handle forms in React?

**Answer:**
Prefer **controlled components** — each input's `value` tied to state, `onChange` updates state, `onSubmit` handles save. Validate before submit. Reset form by clearing state or changing `key` on form component.

For large forms, consider React Hook Form (mention awareness — not required for junior/mid).

---

### Q: What is event delegation in React?

**Answer:**
React attaches event listeners at the root (SyntheticEvent system in older docs; React 17+ attaches to root container). Events bubble and React invokes your handler. `e.stopPropagation()` prevents bubbling. `e.preventDefault()` prevents default browser behavior (e.g. form submit reload).

---

## Section 8: Data Fetching

### Q: Where and how do you fetch data in React?

**Answer:**

| Approach | When |
|----------|------|
| useEffect + fetch | Learning, simple apps |
| React Router loaders | Before route render |
| React Query / SWR | Production server-state caching |
| Redux thunk | When data is part of global client workflow |

Always handle **loading**, **error**, and **empty** states. Cancel or ignore stale requests on unmount (AbortController).

---

### Q: What is stale closure in React?

**Answer:**
A closure capturing old state/props from a previous render. Common in `setTimeout` or effects with missing dependencies.

```jsx
// ❌ Stale employees
useEffect(() => {
  setTimeout(() => console.log(employees.length), 3000);
}, []); // employees frozen at mount value

// ✅ Add dependency or use functional update
```

---

## Section 9: Testing (Common Interview Topic)

> Full guide: [REACT_TESTING_GUIDE.md](./REACT_TESTING_GUIDE.md)

### Q: How do you test React components?

**Answer:**
- **React Testing Library** — test behavior, not implementation ("click button → row disappears")
- **Unit test reducers/hooks** — pure functions in isolation
- **Mock API** — MSW (Mock Service Worker) or jest mock fetch
- Avoid testing internal state — test what user sees

```jsx
// Example mental model
render(<EmployeeList employees={mock} onDelete={mockDelete} />);
await userEvent.click(screen.getByRole('button', { name: /delete/i }));
expect(mockDelete).toHaveBeenCalledWith(1);
```

---

## Section 10: Behavioral & Scenario Questions

### Q: Tell me about a React project you built.

**Structure (STAR):**
- **Situation:** Employee dashboard for refreshing React skills
- **Task:** CRUD, search, filter, pagination with progressive state management
- **Action:** Built with useState → Context → useReducer → Redux; memoized list rows after profiling
- **Result:** Understood trade-offs; ready for Next.js with solid client-state foundation

---

### Q: How do you debug a React performance issue?

**Answer:**
1. Reproduce with React DevTools Profiler
2. Identify components re-rendering excessively
3. Check for unstable props (inline objects/functions)
4. Check for state too high in tree
5. Apply targeted memoization or colocation
6. Measure again — verify improvement

---

### Q: How would you migrate a class component to hooks?

**Answer:**
1. Convert render → return JSX in function
2. `this.state` → `useState`
3. `componentDidMount/Update/Unmount` → `useEffect`
4. `this.ref` → `useRef`
5. Class methods → functions or `useCallback`
6. Remove `this` bindings

See [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md).

---

## Whiteboard Exercises

Practice drawing these from memory:

### 1. React Data Flow
```
Action → setState/dispatch → Re-render → Virtual DOM diff → DOM update → useEffect
```

### 2. Employee Dashboard Component Tree
```
App → Layout → Toolbar (Search, Filter, Sort) + EmployeeList → EmployeeRow
            → EmployeeForm (modal)
```

### 3. Redux Cycle
```
UI → dispatch(action) → reducer → new state → useSelector → UI
```

### 4. useEffect Lifecycle
```
Mount → effect → (deps change → cleanup → effect) → Unmount → cleanup
```

---

## Coding Challenge Prep

Common live-coding tasks — practice with the Employee Dashboard:

| Challenge | Concepts Tested |
|-----------|-----------------|
| Build a counter | useState |
| Todo list CRUD | Array state, keys, immutability |
| Debounced search | useEffect, cleanup |
| Fetch and display list | useEffect, loading/error |
| Modal form | Conditional render, controlled form |
| Filter + sort list | Derived state, useMemo |
| Infinite scroll / pagination | Slice, state, useEffect |
| useReducer todo | Reducer pattern |
| Custom hook `useFetch` | Hook extraction |

---

## Common Mistakes Interviewers Listen For

| Red Flag | Strong Signal |
|----------|---------------|
| "Virtual DOM is always faster" | "Enables declarative UI and batched updates" |
| "Redux replaces all state" | "Redux for complex global client state; local state is fine" |
| "useEffect for every computation" | "Derive in render; effects for synchronization" |
| "Mutate state for performance" | "Immutable updates for predictability" |
| "Memo everything" | "Profile first, optimize hotspots" |
| "Context is Redux" | "Different tools; different trade-offs" |

---

## Senior-Level Differentiators

Show depth with these talking points:

1. **Concurrent React** — `useTransition`, `useDeferredValue` for non-urgent updates
2. **Server vs client state** — React Query for server cache, Redux/Context for UI state
3. **Colocation** — state lives close to usage until sharing is required
4. **Composition model** — no inheritance; hooks over HOCs
5. **Accessibility** — semantic HTML, keyboard nav, ARIA when building forms/tables
6. **Error boundaries** — graceful failure for route sections
7. **Next.js bridge** — "I understand client routing and state; Next.js adds RSC and caching" ([NEXTJS_BRIDGE.md](./NEXTJS_BRIDGE.md))

---

## Section 11: React Query & Server State

> Full guide: [REACT_QUERY_GUIDE.md](./REACT_QUERY_GUIDE.md)

### Q: What is server state vs client state?

**Answer:** Server state is fetched from APIs, can become stale, and is shared across users — use React Query. Client state is local UI state (modals, form drafts, selections) — use useState, Context, or Redux.

### Q: React Query vs Redux?

**Answer:** React Query for server/async data with caching and refetch. Redux for complex client application state. Complementary, not competing.

---

## Section 12: Next.js (Post-Refresher)

> Full guide: [NEXTJS_BRIDGE.md](./NEXTJS_BRIDGE.md) — includes 30 Next.js Q&As

### Q: Server Component vs Client Component?

**Answer:** Server Components render on server, can async fetch, no hooks or events, zero client JS. Client Components (`'use client'`) handle interactivity with full hook support.

### Q: What replaces useEffect fetch in Next.js?

**Answer:** Async Server Component with direct fetch or DB access. Use `loading.jsx` for loading UI and React Query in Client Components when you need polling or optimistic updates.

---

## Mock Interview — 30 Minute Session

**Minute 0–5:** Intro + walk through Employee Dashboard architecture  
**Minute 5–15:** Core questions (state, effects, keys, immutability)  
**Minute 15–25:** Live code — debounced search or CRUD row  
**Minute 25–30:** Your questions + "Context vs Redux for this app?"

---

## Document Map — What to Read When

| Interview Topic | Primary Doc |
|-----------------|-------------|
| Rendering, reconciliation, memo | [REACT_RENDERING_GUIDE.md](./REACT_RENDERING_GUIDE.md) |
| Routing, params, navigation | [REACT_ROUTER_GUIDE.md](./REACT_ROUTER_GUIDE.md) |
| Composition, hooks, patterns | [REACT_PATTERNS.md](./REACT_PATTERNS.md) |
| Hooks reference | [REACT_CONCEPTS.md](./REACT_CONCEPTS.md) |
| Lifecycle | [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) |
| Redux | [REDUX_GUIDE.md](./REDUX_GUIDE.md) |
| Testing | [REACT_TESTING_GUIDE.md](./REACT_TESTING_GUIDE.md) |
| Server state / React Query | [REACT_QUERY_GUIDE.md](./REACT_QUERY_GUIDE.md) |
| Next.js transition | [NEXTJS_BRIDGE.md](./NEXTJS_BRIDGE.md) |
| Feature deep dives | [features/FEATURES.md](./features/FEATURES.md) |
| Build practice | [STUDY_PLAN.md](./STUDY_PLAN.md) |

---

## Final Checklist — Day Before Interview

- [ ] Explain Virtual DOM and reconciliation in 60 seconds
- [ ] Write immutable add/update/delete for employee array from memory
- [ ] Draw useEffect lifecycle with cleanup
- [ ] Compare useState, Context, useReducer, Redux with trade-offs
- [ ] Explain controlled vs uncontrolled inputs
- [ ] Describe one performance optimization you made and how you measured it
- [ ] Walk through a fetch flow: loading → success → error → cleanup
- [ ] Answer "Why keys?" without saying "because React docs say so"
- [ ] Connect your project to Next.js: "Same concepts, server adds RSC and caching"

Good luck. Understanding beats memorization — if you built the Employee Dashboard phase by phase, you already have real stories to tell.
