---
name: ragna-react
description: >-
  House style for writing React code: arrow-function components, props typed
  with a named `<Component>Props` interface, boolean props prefixed with
  `is`/`has`/`should`, no `useEffect` unless it is
  genuinely required, and minimal use of other hooks. Use automatically whenever you are about
  to write, edit, refactor, or review React code — components, hooks, or any
  .tsx/.jsx file — even when the user does not mention React or this skill.
  Also use when the user types /ragna-react.
---

# Ragna React

The style to follow whenever React code is written or changed. Apply it to every component and hook you touch, not only the first one.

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
- Prefix boolean props with a word that reads as a yes/no question: `is`, `has`, `should`, `can`, or `was`. Write `isVisible`, `hasError`, `shouldAutoFocus`, `canEdit`, not `visible`, `error`, `autoFocus`, `editable`. The prefix makes it obvious at the call site that the prop is a boolean and not a value or a callback.

  ```tsx
  interface ToastProps {
    message: string;
    isVisible: boolean;
    hasCloseButton?: boolean;
  }
  ```

  The exception is a prop forwarded to a native element or third-party component that defines its own name, such as `disabled`, `checked`, or `open`; keep that name so it passes through unchanged.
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

## Code comments

Do not write comments by default. Names, types, and structure should explain the code. Only comment an intentional decision a reader could not infer, such as why an obvious alternative was rejected. Never narrate the change or refer to earlier implementations.

## Before finishing

Re-read every component and hook you changed and confirm:

1. Components and helpers use arrow syntax.
2. Every component's props use a named `<ComponentName>Props` interface.
3. Every boolean prop you defined starts with `is`, `has`, `should`, `can`, or `was`.
4. No `useEffect` remains unless it meets the bar above.
5. No `useMemo`, `useCallback`, or `useRef` remains without a concrete need.
