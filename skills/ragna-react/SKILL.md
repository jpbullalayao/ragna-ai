---
name: ragna-react
description: >-
  House style for writing React code: arrow-function components, props typed
  with a named `<Component>Props` interface, boolean props prefixed with
  `is`/`has`/`should`, and no `useEffect`, `useCallback`, or `useMemo`.
  Use automatically whenever you are about to write, edit, refactor, or
  review React code — components, hooks, or any .tsx/.jsx file — even when
  the user does not mention React or this skill. Also use when the user
  types /ragna-react.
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

### Do not write `useEffect`, `useCallback`, or `useMemo`

Do not write `useEffect`, `useCallback`, or `useMemo`. Do not substitute `useLayoutEffect` for `useEffect`, and do not wrap a function in `useMemo` to stand in for `useCallback`.

| If a `useEffect` would… | Do this instead |
|---|---|
| Compute a value from props or state | Compute it during render. |
| Reset state when a prop changes | Give the component a `key` tied to that prop, or derive the value during render. |
| Respond to a user action (submit, click, select) | Do the work in the event handler. |
| Fetch data | Use the project's data-fetching layer (React Query, SWR, server components, route loaders). |
| Subscribe to an external store | Use `useSyncExternalStore` or the store's own hook. |
| Notify a parent when state changes | Call the parent's callback in the same event handler that changes the state. |
| Chain state updates (A changes, so set B) | Compute B during render, or set both in the handler. |

The only time a `useEffect` is allowed is when every row above has been ruled out and the effect synchronizes React with something **outside** React: browser or third-party APIs that have no React binding (resize observers, media queries, websockets, non-React widgets). It must have a cleanup when it subscribes to anything, a complete dependency list, and a reason obvious from the code. If the reason is not obvious, add a short comment saying why no alternative works.

| If a `useCallback` or `useMemo` would… | Do this instead |
|---|---|
| Cache a derived value | Compute it during render. |
| Stabilize a function passed to a child | Pass an inline function, or define the handler in the child. |
| Avoid re-renders | Move state down, split the component, or derive values during render. |
| Satisfy a library that wants a stable identity | Restructure so the value is created once (module scope, state initializer, or the library's own API). |

### Other hooks

- `useState` is fine.
- Avoid `useRef` by default. Reaching for it usually means the component is structured wrongly: restructure first (move state down, split the component, derive values during render). Use it only when there is no other option, for example a DOM node an imperative API requires.
- Do not write a custom hook just to wrap a single call or to hide a few lines. Write one when it bundles state and behavior that several components share. A custom hook must also follow this section: no `useEffect`, `useCallback`, or `useMemo`.

## Code comments

Do not write comments by default. Names, types, and structure should explain the code. Only comment an intentional decision a reader could not infer, such as why an obvious alternative was rejected. Never narrate the change or refer to earlier implementations.

## Before finishing

Re-read every component and hook you changed and confirm:

1. Components and helpers use arrow syntax.
2. Every component's props use a named `<ComponentName>Props` interface.
3. Every boolean prop you defined starts with `is`, `has`, `should`, `can`, or `was`.
4. No `useEffect`, `useCallback`, or `useMemo` remains unless a `useEffect` meets the bar above.
5. No `useRef` remains without a concrete need.
