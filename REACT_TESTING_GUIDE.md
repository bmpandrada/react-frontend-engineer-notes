# React Testing Guide — Vitest, RTL, and Interview Prep

Testing React apps is a **core skill** for frontend interviews and production work. This guide teaches testing from first principles using the Employee Management Dashboard — the same app you build in Phases 1–8.

---

## Why Testing Matters

| Without Tests | With Tests |
|---------------|------------|
| Manual click-through after every change | Automated confidence on save |
| Fear of refactoring | Safe refactors with fast feedback |
| Bugs found in production | Bugs caught before merge |
| "It works on my machine" | Reproducible behavior |

Testing does **not** mean 100% coverage on day one. It means testing **behavior that matters**: CRUD works, search filters correctly, forms validate, API errors show messages.

**Senior note:** Tests are documentation that executes. A good test answers: *"When the user deletes an employee, does the row disappear?"* — not *"Does `setEmployees` get called?"*

---

## The Testing Pyramid

```
                    ┌─────────┐
                    │   E2E   │  Few — slow, expensive, high confidence
                    │ Playwright│  "User logs in, adds employee, sees row"
                    └────┬────┘
                         │
              ┌──────────┴──────────┐
              │    Integration     │  Some — multiple components together
              │  RTL + MSW         │  "Search filters list after API loads"
              └──────────┬─────────┘
                         │
        ┌────────────────┴────────────────┐
        │         Unit Tests               │  Many — fast, isolated
        │  reducers, hooks, utilities      │  "employeeReducer DELETE removes id"
        └───────────────────────────────────┘
```

### What to Test at Each Level — Employee Dashboard

| Level | Example | Tool |
|-------|---------|------|
| **Unit** | `employeeReducer` DELETE action | Vitest |
| **Unit** | `filterEmployees(list, query)` utility | Vitest |
| **Integration** | `EmployeeForm` submit adds row to list | RTL + Vitest |
| **Integration** | `EmployeeListPage` loads from mocked API | RTL + MSW |
| **E2E** | Full add → edit → delete flow in browser | Playwright / Cypress |

**Rule of thumb:** More unit tests, fewer E2E. E2E catches real user flows; unit tests catch logic bugs fast.

---

## Unit vs Integration vs E2E

```
┌──────────────┬─────────────────┬──────────────────┬─────────────┐
│              │ Unit            │ Integration      │ E2E         │
├──────────────┼─────────────────┼──────────────────┼─────────────┤
│ Scope        │ One function    │ Components +     │ Full app in │
│              │ or hook         │ mocked deps        │ real browser│
│ Speed        │ Milliseconds    │ Seconds          │ Minutes     │
│ Confidence   │ Logic correct   │ UI behavior      │ Real UX     │
│ Mocking      │ Minimal         │ API, router      │ Real backend│
│ Employee ex. │ reducer test    │ form + list test │ login flow  │
└──────────────┴─────────────────┴──────────────────┴─────────────┘
```

### Interview Answer
> "Unit tests verify pure logic in isolation. Integration tests render components with React Testing Library and mock external dependencies. E2E tests simulate real users in a browser. I use the pyramid: many fast unit tests, focused integration tests for critical flows, a small E2E suite for smoke tests."

---

## Tooling — Vitest + React Testing Library

The Employee Dashboard uses **Vite**, so **Vitest** is the natural test runner (Jest-compatible API, faster with Vite).

### Setup (when you add testing to the project)

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom msw
```

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.js',
  },
});
```

```javascript
// src/test/setup.js
import '@testing-library/jest-dom';
```

```json
// package.json scripts
"test": "vitest",
"test:run": "vitest run",
"test:coverage": "vitest run --coverage"
```

---

## Jest Concepts (Still Relevant in Interviews)

Vitest mirrors Jest. Know these APIs — interviewers often say "Jest" even when teams use Vitest.

| API | Purpose |
|-----|---------|
| `describe(name, fn)` | Group related tests |
| `it` / `test` | Single test case |
| `expect(value).toBe(x)` | Assertion (strict equality) |
| `expect(value).toEqual(x)` | Deep equality |
| `beforeEach` / `afterEach` | Setup / teardown per test |
| `vi.fn()` (Vitest) / `jest.fn()` | Mock function |
| `vi.mock()` | Mock entire module |

```javascript
describe('employeeReducer', () => {
  it('removes employee by id', () => {
    const state = { employees: [{ id: 1, name: 'Jane' }] };
    const next = employeeReducer(state, { type: 'DELETE', payload: 1 });
    expect(next.employees).toHaveLength(0);
  });
});
```

---

## React Testing Library (RTL) — Core Philosophy

> **"The more your tests resemble the way your software is used, the more confidence they can give you."** — Kent C. Dodds

### What RTL Tests
- What the **user sees** (text, roles, labels)
- What the **user does** (click, type, submit)

### What RTL Avoids
- Implementation details (`state.employees.length`, private methods)
- Shallow rendering entire component trees without user interaction
- Testing that a specific hook was called (unless testing the hook itself)

---

## render()

Renders a React component into a virtual DOM (jsdom) for testing.

```jsx
import { render, screen } from '@testing-library/react';
import EmployeeRow from '../components/EmployeeRow';

test('displays employee name and department', () => {
  const employee = {
    id: 1,
    name: 'Jane Doe',
    department: 'Engineering',
    email: 'jane@company.com',
    role: 'Developer',
    active: true,
  };

  render(
    <EmployeeRow
      employee={employee}
      onEdit={() => {}}
      onDelete={() => {}}
    />
  );

  expect(screen.getByText('Jane Doe')).toBeInTheDocument();
  expect(screen.getByText('Engineering')).toBeInTheDocument();
});
```

### Custom Render with Providers

When components need Context or Router, wrap in a test helper:

```jsx
// src/test/test-utils.jsx
import { render } from '@testing-library/react';
import { BrowserRouter } from 'react-router';
import { EmployeeProvider } from '../context/EmployeeContext';

function AllProviders({ children }) {
  return (
    <BrowserRouter>
      <EmployeeProvider>{children}</EmployeeProvider>
    </BrowserRouter>
  );
}

export function renderWithProviders(ui, options) {
  return render(ui, { wrapper: AllProviders, ...options });
}
```

**Senior note:** One `renderWithProviders` file beats repeating Provider boilerplate in 40 test files.

---

## screen

`screen` queries the document the way assistive technology and users do.

### Query Priority (use in this order)

| Priority | Query | Example |
|----------|-------|---------|
| 1 | `getByRole` | `getByRole('button', { name: /delete/i })` |
| 2 | `getByLabelText` | `getByLabelText(/email/i)` |
| 3 | `getByPlaceholderText` | `getByPlaceholderText(/search/i)` |
| 4 | `getByText` | `getByText('Jane Doe')` |
| 5 | `getByTestId` | Last resort — `getByTestId('employee-row')` |

### Query Variants

| Variant | No match | 1 match | 2+ matches | Async |
|---------|----------|---------|------------|-------|
| `getBy` | throw | return | throw | no |
| `queryBy` | null | return | throw | no |
| `findBy` | throw | return | throw | yes |

```jsx
// Element should NOT exist after delete
expect(screen.queryByText('Jane Doe')).not.toBeInTheDocument();

// Wait for async load
expect(await screen.findByText('Jane Doe')).toBeInTheDocument();
```

---

## fireEvent vs userEvent

### fireEvent — low-level DOM events

```jsx
import { fireEvent, render, screen } from '@testing-library/react';

fireEvent.change(screen.getByLabelText(/name/i), {
  target: { value: 'New Employee' },
});
fireEvent.click(screen.getByRole('button', { name: /save/i }));
```

Fast. Does one event. Doesn't simulate full user behavior (focus, keydown, etc.).

### userEvent — preferred for interactions

```jsx
import userEvent from '@testing-library/user-event';

const user = userEvent.setup();

await user.type(screen.getByLabelText(/name/i), 'New Employee');
await user.click(screen.getByRole('button', { name: /save/i }));
```

Simulates realistic typing, tabbing, clicking. **Prefer userEvent** in integration tests.

```
User types "Jane" in search:

fireEvent:  change event with value "Jane" (one shot)
userEvent:  keydown J → keydown a → keydown n → keydown e (realistic)
```

---

## Mock Functions

Track calls and replace real implementations.

```jsx
import { vi } from 'vitest';

test('calls onDelete with employee id when Delete clicked', async () => {
  const user = userEvent.setup();
  const handleDelete = vi.fn();

  render(
    <EmployeeRow
      employee={{ id: 3, name: 'Alice', department: 'Engineering' }}
      onDelete={handleDelete}
      onEdit={() => {}}
    />
  );

  await user.click(screen.getByRole('button', { name: /delete/i }));

  expect(handleDelete).toHaveBeenCalledTimes(1);
  expect(handleDelete).toHaveBeenCalledWith(3);
});
```

### Mock Return Values

```jsx
const fetchEmployees = vi.fn().mockResolvedValue(mockEmployees);
const fetchEmployees = vi.fn().mockRejectedValue(new Error('Network error'));
```

---

## Mock API Requests

### Approach 1 — Mock the module (simple)

```javascript
// fetchEmployees.test.js
import { vi } from 'vitest';

vi.mock('../data/fetchEmployees', () => ({
  fetchEmployees: vi.fn(() =>
    Promise.resolve([
      { id: 1, name: 'Jane Doe', department: 'Engineering' },
    ])
  ),
}));
```

### Approach 2 — MSW (recommended for integration)

Intercepts network at the HTTP level — components use real `fetch`.

---

## MSW (Mock Service Worker)

MSW intercepts requests in tests (and optionally in browser dev) without changing app code.

```
Component calls fetch('/api/employees')
         │
         ▼
    MSW handler intercepts
         │
         ├── returns mock JSON (success test)
         └── returns 500 (error test)
         │
         ▼
    Component renders list or error
```

### Setup

```javascript
// src/test/mocks/handlers.js
import { http, HttpResponse } from 'msw';
import { mockEmployees } from '../../data/mockEmployees';

export const handlers = [
  http.get('/api/employees', () => {
    return HttpResponse.json(mockEmployees);
  }),

  http.post('/api/employees', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ ...body, id: Date.now() }, { status: 201 });
  }),

  http.delete('/api/employees/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id });
  }),
];
```

```javascript
// src/test/mocks/server.js
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```javascript
// src/test/setup.js
import '@testing-library/jest-dom';
import { server } from './mocks/server';
import { beforeAll, afterEach, afterAll } from 'vitest';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Override Handler Per Test

```javascript
import { http, HttpResponse } from 'msw';
import { server } from '../test/mocks/server';

test('shows error when API fails', async () => {
  server.use(
    http.get('/api/employees', () => {
      return HttpResponse.json({ message: 'Server error' }, { status: 500 });
    })
  );

  render(<EmployeeListPage />);

  expect(await screen.findByText(/something went wrong/i)).toBeInTheDocument();
});
```

**Senior note:** MSW scales better than mocking fetch in every test file. One handler file mirrors your API contract.

---

## Testing Custom Hooks

Use `@testing-library/react`'s `renderHook`.

```jsx
import { renderHook, act } from '@testing-library/react';
import { useEmployeeSearch } from '../hooks/useEmployeeSearch';
import { mockEmployees } from '../data/mockEmployees';

test('filters employees by search query', () => {
  const { result } = renderHook(() => useEmployeeSearch(mockEmployees));

  act(() => {
    result.current.setSearch('jane');
  });

  expect(result.current.filtered).toHaveLength(1);
  expect(result.current.filtered[0].name).toBe('Jane Doe');
});
```

### Hook with Context

```jsx
const wrapper = ({ children }) => (
  <EmployeeProvider>{children}</EmployeeProvider>
);

const { result } = renderHook(() => useEmployees(), { wrapper });
```

---

## Testing Reducers

Pure functions — easiest and highest-value tests. No DOM needed.

```javascript
// employeeReducer.test.js
import { describe, it, expect } from 'vitest';
import { employeeReducer, initialState } from './employeeReducer';

describe('employeeReducer', () => {
  it('ADD_EMPLOYEE appends to list', () => {
    const newEmployee = { id: 99, name: 'Test User', department: 'HR' };
    const state = employeeReducer(initialState, {
      type: 'ADD_EMPLOYEE',
      payload: newEmployee,
    });

    expect(state.employees).toContainEqual(newEmployee);
  });

  it('DELETE_EMPLOYEE removes by id', () => {
    const stateWithOne = {
      ...initialState,
      employees: [{ id: 1, name: 'Jane' }, { id: 2, name: 'John' }],
    };

    const state = employeeReducer(stateWithOne, {
      type: 'DELETE_EMPLOYEE',
      payload: { id: 1 },
    });

    expect(state.employees).toHaveLength(1);
    expect(state.employees[0].id).toBe(2);
  });

  it('SET_SEARCH resets pagination to page 1', () => {
    const state = employeeReducer(
      { ...initialState, pagination: { page: 3, pageSize: 10 } },
      { type: 'SET_SEARCH', payload: 'jane' }
    );

    expect(state.filters.search).toBe('jane');
    expect(state.pagination.page).toBe(1);
  });
});
```

**Test every action type once.** Reducers are the contract of your state machine.

---

## Testing Forms

Test **user-visible behavior**: validation messages, submit success, disabled states.

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import EmployeeForm from '../components/EmployeeForm';

test('shows validation error when name is empty', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(<EmployeeForm mode="add" onSubmit={onSubmit} onClose={() => {}} />);

  await user.click(screen.getByRole('button', { name: /save/i }));

  expect(screen.getByText(/name is required/i)).toBeInTheDocument();
  expect(onSubmit).not.toHaveBeenCalled();
});

test('submits form with valid data', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(<EmployeeForm mode="add" onSubmit={onSubmit} onClose={() => {}} />);

  await user.type(screen.getByLabelText(/name/i), 'New Hire');
  await user.type(screen.getByLabelText(/email/i), 'new@company.com');
  await user.selectOptions(screen.getByLabelText(/department/i), 'Engineering');
  await user.click(screen.getByRole('button', { name: /save/i }));

  expect(onSubmit).toHaveBeenCalledWith(
    expect.objectContaining({
      name: 'New Hire',
      email: 'new@company.com',
      department: 'Engineering',
    })
  );
});

test('pre-fills form in edit mode', () => {
  render(
    <EmployeeForm
      mode="edit"
      initialValues={{ name: 'Jane Doe', email: 'jane@company.com', department: 'Engineering' }}
      onSubmit={() => {}}
      onClose={() => {}}
    />
  );

  expect(screen.getByLabelText(/name/i)).toHaveValue('Jane Doe');
});
```

### Form Testing Checklist

- [ ] Required field validation
- [ ] Successful submit calls handler with correct data
- [ ] Edit mode pre-fills values
- [ ] Cancel/close does not submit
- [ ] Error from API shows message (with MSW)

---

## Testing React Router Pages

Use `MemoryRouter` with initial entries for predictable URLs.

```jsx
import { MemoryRouter, Routes, Route } from 'react-router';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import EmployeeListPage from '../pages/EmployeeListPage';
import EmployeeDetailPage from '../pages/EmployeeDetailPage';

function renderApp(initialRoute = '/') {
  return render(
    <MemoryRouter initialEntries={[initialRoute]}>
      <Routes>
        <Route path="/" element={<EmployeeListPage />} />
        <Route path="/employees/:id" element={<EmployeeDetailPage />} />
      </Routes>
    </MemoryRouter>
  );
}

test('navigates to employee detail on row click', async () => {
  const user = userEvent.setup();
  renderApp('/');

  await user.click(await screen.findByRole('link', { name: /jane doe/i }));

  expect(screen.getByRole('heading', { name: /jane doe/i })).toBeInTheDocument();
});

test('shows employee detail for valid id param', async () => {
  renderApp('/employees/1');

  expect(await screen.findByText('jane.doe@company.com')).toBeInTheDocument();
});
```

```
MemoryRouter initialEntries=['/employees/3']
         │
         ▼
  EmployeeDetailPage
  useParams() → { id: '3' }
         │
         ▼
  Renders employee #3 or Not Found
```

---

## Integration Test Example — Full Flow

```jsx
test('user can search and delete an employee', async () => {
  const user = userEvent.setup();
  renderWithProviders(<App />);

  // Wait for API load (MSW)
  expect(await screen.findByText('Jane Doe')).toBeInTheDocument();
  expect(screen.getByText('John Smith')).toBeInTheDocument();

  // Search
  await user.type(screen.getByRole('searchbox'), 'jane');
  expect(screen.queryByText('John Smith')).not.toBeInTheDocument();

  // Clear search
  await user.clear(screen.getByRole('searchbox'));
  expect(await screen.findByText('John Smith')).toBeInTheDocument();

  // Delete
  await user.click(screen.getAllByRole('button', { name: /delete/i })[0]);
  expect(screen.queryByText('Jane Doe')).not.toBeInTheDocument();
});
```

---

## Common Testing Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Testing implementation details | Brittle tests break on refactor | Query by role/label/text |
| Using `getByTestId` everywhere | Not user-centric | Prefer `getByRole` |
| Not awaiting async updates | Flaky tests | `findBy`, `waitFor`, `await userEvent` |
| Testing internal state | Couples to React internals | Assert DOM output |
| Snapshot everything | Noise, false confidence | Snapshot stable UI only |
| Mocking child components | Miss integration bugs | Mock boundaries (API), not children |
| No cleanup between tests | State leaks | RTL auto-cleanup; MSW `resetHandlers` |
| fireEvent for complex flows | Unrealistic | userEvent |
| Testing Redux by store.getState | Bypasses UI | Dispatch via user actions or test reducer separately |

---

## Architecture — Test File Organization

```
employee-dashboard/
└── src/
    ├── components/
    │   ├── EmployeeList.jsx
    │   └── EmployeeList.test.jsx      ← co-located
    ├── hooks/
    │   ├── useEmployeeSearch.js
    │   └── useEmployeeSearch.test.js
    ├── reducers/
    │   ├── employeeReducer.js
    │   └── employeeReducer.test.js
    └── test/
        ├── setup.js
        ├── test-utils.jsx
        └── mocks/
            ├── handlers.js
            └── server.js
```

```
Test execution flow:

vitest run
    │
    ├── setup.js (MSW server start, jest-dom)
    │
    ├── employeeReducer.test.js  (fast, no DOM)
    ├── useEmployeeSearch.test.js
    └── EmployeeForm.test.jsx    (RTL + userEvent)
```

---

## Practical Exercises

### Exercise 1 — Reducer (15 min)
Write tests for `UPDATE_EMPLOYEE` and `SET_DEPARTMENT_FILTER` in `employeeReducer`.

### Exercise 2 — Presentational Component (20 min)
Test `EmployeeRow` renders all columns and calls `onDelete` with correct id.

### Exercise 3 — Form Validation (25 min)
Test `EmployeeForm` rejects empty email and accepts valid submission.

### Exercise 4 — MSW Integration (30 min)
Test `EmployeeListPage` shows spinner → list on success, error message on 500.

### Exercise 5 — Router (25 min)
Test `/employees/999` shows not found or redirects.

### Exercise 6 — Custom Hook (20 min)
Test `useDepartmentFilter` returns only Engineering employees.

---

## Interview Questions & Answers

### Q1: What is the difference between unit and integration tests in React?

> Unit tests verify isolated logic like reducers or utilities without rendering. Integration tests render components with RTL, simulate user interactions, and assert DOM outcomes — often with mocked APIs via MSW.

### Q2: What is React Testing Library's philosophy?

> Test how users interact with the app, not implementation details. Query by accessible roles and labels. Avoid testing internal state or shallow-rendering everything.

### Q3: getByRole vs getByTestId?

> `getByRole` reflects accessibility and user behavior — preferred. `getByTestId` is an escape hatch when roles/labels aren't available.

### Q4: What is MSW and why use it over mocking fetch?

> Mock Service Worker intercepts HTTP requests at the network layer. Components use real fetch; tests control responses centrally. More realistic than mocking fetch in each test.

### Q5: How do you test async data loading?

> Render component, use `findBy` or `waitFor` to wait for content after MSW returns data. Test loading state appears first if relevant.

### Q6: How do you test custom hooks?

> `renderHook` from RTL, wrap with providers if needed, call hook methods inside `act()`, assert return values.

### Q7: What should you not test?

> Third-party libraries, implementation details, trivial getters, snapshot of entire pages that change often. Focus on user-critical behavior.

### Q8: fireEvent vs userEvent?

> userEvent simulates full user interaction sequences and is preferred for integration tests. fireEvent dispatches single low-level events.

### Q9: How do you test Redux components?

> Option A: test reducer separately (unit). Option B: render with Provider and test via UI. Option C: test connected behavior with mock store. Prefer A + B.

### Q10: Vitest vs Jest?

> Vitest is Vite-native with Jest-compatible API, faster for Vite projects. Jest is the ecosystem default for Create React App and many legacy setups. Concepts transfer directly.

---

## Related Docs

- [INTERVIEW_PREP.md](INTERVIEW_PREP.md) — Section 9: Testing
- [REACT_PATTERNS.md](./REACT_PATTERNS.md) — Container/presentational aids testability
- [REACT_QUERY_GUIDE.md](./REACT_QUERY_GUIDE.md) — Testing with QueryClientProvider
- [NEXTJS_BRIDGE.md](./NEXTJS_BRIDGE.md) — Testing Server Components (different tools)
