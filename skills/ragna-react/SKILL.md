---
name: ragna-react
description: >-
  House style for writing React code: arrow-function components, props typed
  with a named `<Component>Props` interface, no `useEffect` unless it is
  genuinely required, minimal use of other hooks, and reuse of existing
  components over new abstractions. Use automatically whenever you are about
  to write, edit, refactor, or review React code — components, hooks, or any
  .tsx/.jsx file — even when the user does not mention React or this skill.
  Also use when the user types /ragna-react.
---

# Ragna React

The style to follow whenever React code is written or changed. Apply it to every component and hook you touch, not only the first one.

Where the repository's own documented conventions are stricter or more specific, follow the repository. Where they are silent, follow this skill.

## Components

- Define components and helper functions with arrow syntax, not `function` declarations.
- Type props with a named interface called `<ComponentName>Props`, declared directly above the component, and use it in the destructured signature. Do not type props inline.

  ```tsx
  interface InvoiceRowProps {
    invoice: Invoice;
    onSelect: (invoiceId: string) => void;
  }

  export const InvoiceRow = ({ invoice, onSelect }: InvoiceRowProps) => (
    ...
  );
  ```

  When a component forwards native element props, extend them in the interface: `interface FileIconProps extends ComponentProps<"svg"> { ... }`.
- Keep one concern per component. Split a component when it has distinct pieces of state or data loading, not merely because it is long.

## Hooks

### `useEffect` is banned by default

Do not use `useEffect` unless there is no other correct way to do the job and the effect makes logical sense: it synchronizes React with something **outside** React. Before writing one, check whether one of these replaces it:

| If the effect would… | Do this instead |
|---|---|
| Compute a value from props or state | Compute it during render. |
| Reset state when a prop changes | Give the component a `key` tied to that prop, or derive the value during render. |
| Respond to a user action (submit, click, select) | Do the work in the event handler. |
| Fetch data | Use the project's data-fetching layer (React Query, SWR, server components, route loaders). |
| Subscribe to an external store | Use `useSyncExternalStore` or the store's own hook. |
| Notify a parent when state changes | Call the parent's callback in the same event handler that changes the state. |
| Chain state updates (A changes, so set B) | Compute B during render, or set both in the handler. |

Legitimate uses are narrow: subscribing to browser or third-party APIs that have no React binding (resize observers, media queries, websockets, non-React widgets), and doing so with a cleanup function. If you write a `useEffect`, it must have a cleanup when it subscribes to anything, a complete dependency list, and a reason obvious from the code. If the reason is not obvious, add a short comment saying why no alternative works.

### Other hooks

- `useState` is fine.
- Avoid `useMemo`, `useCallback`, and `useRef` by default. Reaching for them usually means the component is structured wrongly: restructure first (move state down, split the component, derive values during render). Use them only when there is no other option, for example `useRef` for a DOM node an imperative API requires, or memoization for a measured performance problem or a library that requires referential stability.
- Do not write a custom hook just to wrap a single call or to hide a few lines. Write one when it bundles state and behavior that several components share.

## Structure and reuse

- Before creating a component, search the codebase for an existing one that does the same job (section containers, icons, buttons, dialogs, empty states) and use it. If it is close but not quite right, extend it with optional props that leave its current callers unchanged, rather than building a parallel version.
- Do not create thin wrapper components for markup that is only used in one feature. Write the markup directly in the component that uses it; extract a shared component only when there is a second real caller.
- Reuse existing helpers (formatting, file extensions, date handling) instead of writing a local copy.
- Keep data loading next to the component that renders its loading, error, and empty states, so each state is handled in one place.

## Code comments

Do not write comments by default. Names, types, and structure should explain the code. Only comment an intentional decision a reader could not infer, such as why an obvious alternative was rejected. Never narrate the change or refer to earlier implementations.

## Tests

- Test behavior through what the user sees: roles, accessible names, and text.
- When a UI change breaks a test's selectors, update the test to match the new UI. Do not add markup to the UI only to satisfy an old test.

## Before finishing

Re-read every component and hook you changed and confirm:

1. Components and helpers use arrow syntax.
2. Every component's props use a named `<ComponentName>Props` interface.
3. No `useEffect` remains unless it meets the bar above.
4. No `useMemo`, `useCallback`, or `useRef` remains without a concrete need.
5. Nothing duplicates an existing component or helper, and no single-use wrapper was introduced.
