---
name: ragna-react
description: >-
  Personal style for writing React code: arrow-function components, props typed
  with a named `<Component>Props` interface, boolean props prefixed with
  `is`/`has`/`should`, and no `useEffect`, `useCallback`, `useMemo`,
  `useLayoutEffect`, or `useRef`.
  Use automatically whenever you are about to write, edit, refactor, or
  review React code — components, hooks, or any .tsx/.jsx file — even when
  the user does not mention React or this skill. Also use when the user
  types /ragna-react.
---

# Ragna React

The style to follow whenever React code is written or changed. Apply it to every component and hook you touch.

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

Do not write `useEffect`, `useCallback`, `useMemo`, `useLayoutEffect`, `useRef`.

## Code comments

Do not write comments by default. Names, types, and structure should explain the code. Only comment an intentional decision a reader could not infer, such as why an obvious alternative was rejected. Never narrate the change or refer to earlier implementations.
