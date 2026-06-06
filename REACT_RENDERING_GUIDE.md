# React Rendering Guide — How React Updates the UI

Understanding **how React renders** is one of the highest-value topics in frontend interviews. This guide explains the render pipeline from first principles, using the Employee Management Dashboard as a running example.

---

## The Big Picture

React is a **UI library** that answers one question: *Given current data, what should be on screen?*

It does **not** directly manipulate the DOM on every change. Instead it:

1. Runs your components to produce a **Virtual DOM** (a lightweight JS tree)
2. **Diffs** the new tree against the previous one (reconciliation)
3. Applies only the necessary changes to the **real DOM** (commit phase)

```
┌─────────────┐     render      ┌──────────────┐    diff     ┌─────────────┐
│ state/props │ ──────────────► │  Virtual DOM │ ──────────► │ Reconciler  │
│   change    │                 │  (JS object) │             │  (Fiber)    │
└─────────────┘                 └──────────────┘             └──────┬──────┘
                                                                    │
                                                                    ▼ commit
                                                             ┌─────────────┐
                                                             │  Real DOM   │
                                                             └─────────────┘
```

---

## Render vs Commit — Two Phases

Every update has **two distinct phases**. Interviewers love this distinction.

| Phase | What Happens | Can Be Interrupted? (React 18+) |
|-------|----------------|-----------------------------------|
| **Render** | Call components, compute new Virtual DOM | Yes (concurrent features) |
| **Commit** | Apply DOM changes, run layout effects, run useEffect | No |

### Render Phase (Pure)
- React calls your function components
- Computes what the UI *should* look like
- Must be **pure** — no side effects, no DOM writes

```jsx
function EmployeeRow({ employee }) {
  // ✅ Pure — same props → same JSX
  return <tr><td>{employee.name}</td></tr>;
}
```

### Commit Phase (Side Effects Allowed)
- React updates the browser DOM
- Runs `useLayoutEffect` (synchronous, before paint)
- Runs `useEffect` (asynchronous, after paint)

**Senior note:** Strict Mode in development **double-invokes** render and some effects to surface impure code. This is intentional — not a bug.

---

## What Triggers a Re-render?

A component re-renders when:

1. **Its state changes** (`useState`, `useReducer`)
2. **Its parent re-renders** (and passes new or same props)
3. **Context it consumes changes**
4. **Its memo comparison fails** (`React.memo` with changed props)

```
App re-renders
    │
    ├── EmployeeList re-renders (child of App)
    │       │
    │       ├── EmployeeRow #1 re-renders
    │       ├── EmployeeRow #2 re-renders
    │       └── EmployeeRow #3 re-renders
    │
    └── SearchBar re-renders
```

### What Does NOT Trigger a Re-render?

| Action | Re-renders? |
|--------|-------------|
| Ref value change (`ref.current = x`) | No |
| Mutating state object in place | No (React doesn't detect it) |
| Parent re-render with same props + memoized child | No (if `React.memo`) |
| Changing variable outside React | No |

### Real-World Example — Employee Dashboard

```jsx
function App() {
  const [employees, setEmployees] = useState(mockEmployees);
  const [searchQuery, setSearchQuery] = useState('');

  // Every keystroke in search → App re-renders → all children re-render
  // (unless optimized with React.memo in Phase 5)
  return (
    <>
      <SearchBar value={searchQuery} onChange={setSearchQuery} />
      <EmployeeList employees={employees} />
    </>
  );
}
```

**Common mistake:** Assuming only the component whose state changed re-renders. By default, **all descendants re-render** too.

---

## Reconciliation — How React Diffs Trees

**Reconciliation** is React's algorithm for comparing the old Virtual DOM tree with the new one and figuring out the minimum DOM operations.

### Rules of Thumb

1. **Different element types** → tear down old subtree, build new one
2. **Same element type** → update attributes, recurse into children
3. **Lists** → use `key` to match items across renders

```
Old tree:                    New tree:
<div>                        <div>
  <EmployeeRow key=1 />        <EmployeeRow key=1 />  ← same key, update props
  <EmployeeRow key=2 />        <EmployeeRow key=3 />  ← key 2 gone, key 3 new
</div>                       </div>
```

### Why Keys Matter

Keys tell React: *"This row is the same employee as before, even if position changed."*

```jsx
// ❌ Bad — index as key when list can delete/reorder
employees.map((emp, index) => <EmployeeRow key={index} employee={emp} />)

// ✅ Good — stable unique id
employees.map(emp => <EmployeeRow key={emp.id} employee={emp} />)
```

**What goes wrong with index keys:**
- Delete employee #1 → React thinks row #2 "became" row #1 → wrong component state preserved
- Sort list → every row remounts → lost focus, animation glitches, poor performance

### Interview Answer
> "Reconciliation is React's diffing algorithm. Keys help React identify which list items correspond across renders so it can update in place instead of destroying and recreating DOM nodes."

---

## The Virtual DOM — What It Actually Is

The Virtual DOM is a **plain JavaScript object** representing UI structure.

```jsx
// JSX you write:
<EmployeeRow employee={emp} onDelete={handleDelete} />

// Roughly becomes:
{
  type: EmployeeRow,
  props: { employee: emp, onDelete: handleDelete },
  key: emp.id,
}
```

### "Is Virtual DOM always faster than direct DOM?"

**No.** Virtual DOM trades raw speed for **predictability and developer experience**.

- Direct DOM manipulation can be faster for one-off updates
- Virtual DOM wins when UI is complex, state-driven, and updated frequently
- React batches updates and applies minimal DOM changes

**Senior note:** Don't say "Virtual DOM is fast" in interviews. Say "Virtual DOM enables declarative UI with efficient batched updates via reconciliation."

---

## React Fiber — The Engine Behind Rendering

**Fiber** is React's internal data structure — each component instance is a "fiber node" in a linked tree.

```
Why Fiber exists (React 16+):
  - Enable interruptible rendering (Concurrent Mode)
  - Prioritize urgent updates (typing) over slow ones (filtering 10k rows)
  - Support Suspense, transitions, and time-slicing
```

### Priority Levels (Simplified)

```
Urgent:     user input, clicks, key presses     → process immediately
Transition: search results, tab switches        → can be deferred (useTransition)
```

### Real-World Example — Deferred Search

```jsx
import { useState, useDeferredValue, useMemo } from 'react';

function EmployeeDashboard({ employees }) {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);

  const filtered = useMemo(
    () => employees.filter(e =>
      e.name.toLowerCase().includes(deferredQuery.toLowerCase())
    ),
    [employees, deferredQuery]
  );

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <EmployeeList employees={filtered} />
    </>
  );
}
```

Typing stays responsive; heavy filter runs on deferred value.

**Senior note:** You don't need Fiber internals for most jobs. Know that it enables concurrent features and that `useTransition` / `useDeferredValue` are the practical APIs.

---

## Batching — Multiple Updates, One Re-render

React **batches** state updates in event handlers and effects (React 18+ batches everywhere including promises and timeouts).

```jsx
function handleAddEmployee(newEmployee) {
  setEmployees(prev => [...prev, newEmployee]);  // ┐
  setIsFormOpen(false);                           // ├─ one re-render
  setEditingEmployee(null);                       // ┘
}
```

### Before React 18
Updates inside `setTimeout`, `fetch` callbacks, or native events were **not** batched → multiple re-renders.

### React 18 Automatic Batching
All updates batch by default regardless of where they originate.

**Interview question:** "How do you force a synchronous re-render mid-function?"
> You generally shouldn't. If you need the DOM updated before continuing, use `flushSync` from `react-dom` — but it's an escape hatch, not a pattern.

---

## Preventing Unnecessary Re-renders

### 1. React.memo — Skip if Props Unchanged

```jsx
const EmployeeRow = React.memo(function EmployeeRow({ employee, onDelete }) {
  return (
    <tr>
      <td>{employee.name}</td>
      <td><button onClick={() => onDelete(employee.id)}>Delete</button></td>
    </tr>
  );
});
```

Shallow comparison: if `employee` and `onDelete` are same reference → skip render.

### 2. useCallback — Stable Function Reference

```jsx
const handleDelete = useCallback((id) => {
  setEmployees(prev => prev.filter(e => e.id !== id));
}, []);
```

Without this, a new function every render → `React.memo` on `EmployeeRow` is useless.

### 3. useMemo — Stable Object / Expensive Compute

```jsx
const sortedEmployees = useMemo(
  () => [...employees].sort((a, b) => a.name.localeCompare(b.name)),
  [employees, sortField, sortOrder]
);
```

### Decision Flowchart

```
Is there a performance problem? ──No──► Don't memoize
         │
        Yes
         │
         ▼
Is render expensive? ──Yes──► useMemo for computation
         │
         ▼
Passing callback/object to memoized child? ──Yes──► useCallback / useMemo
         │
         ▼
List item re-renders on unrelated parent updates? ──Yes──► React.memo on row
```

**Senior note:** Profile first with React DevTools Profiler. Memoization has a cost (comparison overhead, mental complexity). Default to simple code.

---

## State Updates and Rendering

### Functional Updates

```jsx
// ❌ Stale closure risk in async code
setEmployees(employees.filter(e => e.id !== id));

// ✅ Always uses latest state
setEmployees(prev => prev.filter(e => e.id !== id));
```

### Immutability and Reference Equality

React detects state changes by **reference** (for objects/arrays):

```jsx
// ❌ Mutate — same reference, no re-render
employees.push(newOne);
setEmployees(employees);

// ✅ New reference — triggers re-render
setEmployees([...employees, newOne]);
```

---

## Rendering Patterns — Quick Reference

| Pattern | Render Behavior |
|---------|-----------------|
| Lift state to App | App re-render → all children unless memoized |
| Context value change | All consumers re-render |
| Redux useSelector | Re-render when selected slice changes |
| Key change on component | Full unmount + remount (state reset) |
| Conditional render `{show && <Form />}` | Mount/unmount toggles |

### Forcing Remount with Key

```jsx
// Reset form state when switching from Add to Edit
<EmployeeForm
  key={editingEmployee?.id ?? 'new'}
  initialValues={editingEmployee}
/>
```

Changing `key` tells React: destroy old instance, create fresh one.

---

## Common Mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Mutating state | UI doesn't update | Return new object/array |
| Index as key in dynamic lists | Wrong row state after delete | Use stable `id` |
| Memoizing everything | Complex code, no gain | Profile, memoize hotspots |
| Side effects in render | Infinite loops, bugs | Move to useEffect |
| Creating objects in render passed to memo child | Memo useless | useMemo or move outside |
| Assuming one setState = one DOM update | Confusion about batching | Trust batching; use functional updates |

---

## React 18+ Rendering Features (Interview Topics)

| API | Purpose |
|-----|---------|
| `createRoot` | New root API (replaces `ReactDOM.render`) |
| `StrictMode` | Double-render in dev to find impure code |
| `useTransition` | Mark updates as non-urgent |
| `useDeferredValue` | Defer expensive derived work |
| `Suspense` | Show fallback while child loads |

---

## Interview Questions & Answers

### Q1: What happens when you call setState?

> React schedules a re-render. During render, your component function runs again with the new state. React diffs the output against the previous Virtual DOM, then commits minimal DOM changes. In React 18, multiple setState calls in the same event are batched into one render.

### Q2: What is reconciliation?

> The algorithm React uses to compare the previous and next Virtual DOM trees and determine the smallest set of DOM mutations needed. Element type changes cause full subtree replacement; keys help match list items across renders.

### Q3: Why shouldn't you mutate state directly?

> React uses reference equality to detect changes. Mutating an array or object in place keeps the same reference, so React skips re-rendering. It also breaks time-travel debugging and predictability.

### Q4: When does React re-render a component?

> When its own state changes, its parent re-renders (default), context it uses changes, or a Redux/ external store subscription fires. Ref updates alone do not cause re-renders.

### Q5: What is the difference between useMemo and React.memo?

> `useMemo` caches a **computed value** inside a component between renders. `React.memo` is a wrapper that prevents a **whole component** from re-rendering if props are shallowly equal.

### Q6: Explain render phase vs commit phase.

> Render is pure: call components, build Virtual DOM, diff. Commit applies DOM updates and runs effects. Render can be interrupted in concurrent mode; commit cannot.

### Q7: What problem do React keys solve?

> Keys identify list items across renders so React can reorder, insert, or delete efficiently without remounting unrelated items or losing local component state.

### Q8: Is the Virtual DOM faster than the real DOM?

> Not inherently. It enables declarative programming and efficient batched updates. For simple cases, direct DOM can be faster. Virtual DOM shines in complex, state-heavy UIs.

---

## Practice Exercise

Open React DevTools → **Profiler** → record while typing in SearchBar (Phase 3+).

1. How many components re-render per keystroke?
2. Wrap `EmployeeRow` in `React.memo` — what changes?
3. Add `useCallback` to `onDelete` — any further change?

Write down your observations — this is exactly what senior interviews expect: **measure, then optimize**.

---

## Related Docs

- [REACT_CONCEPTS.md](./REACT_CONCEPTS.md) — useMemo, useCallback, React.memo
- [LIFECYCLE_GUIDE.md](./LIFECYCLE_GUIDE.md) — when effects run after commit
- [REACT_PATTERNS.md](./REACT_PATTERNS.md) — composition patterns that affect render trees
- [INTERVIEW_PREP.md](INTERVIEW_PREP.md) — full interview question bank
