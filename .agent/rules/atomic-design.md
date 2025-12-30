---
trigger: always_on
---

# React & Component Architecture Rules

## 1. Architectural Pattern: Atomic Design
Organize components using a strict Atomic Design hierarchy:
- **atoms/**: Basic primitives (Button, Input, Icon).
- **molecules/**: Simple combinations of atoms (SearchBox, ProfileCard).
- **organisms/**: Complex UI sections (Header, Sidebar, LoginForm).
- **templates/**: Page layouts without specific data binding.

## 2. Separation of Concerns (SRP)
Strictly decouple Logic and UI.
- **UI Components (`.component.tsx`):** Purely presentational. Must only handle rendering and receive data/callbacks via props.
- **Logic (Custom Hooks):** All business logic, state management, and side effects must be extracted into custom hooks.

## 3. Co-location Strategy
- **Global Logic:** If a hook is reusable across multiple distinct components, place it in `@/src/hooks`.
- **Component-Specific Logic:** If a hook is tightly coupled to a specific component, it must be **co-located** inside that component's folder.

## 4. Naming & File Conventions
- **Folders:** Must use **PascalCase** (e.g., `ProfileCard`, `SubmitButton`).
- **Component Files:** Must use **PascalCase** with the specific suffix `.component.tsx`.
- **Barrel Files:** Every component folder must contain an `index.ts` to export the component.

## 5. Folder Structure Blueprint
The agent must strictly follow this file tree structure when creating new components:

```text
src/components/
├── {atomic-level}/                   <-- (atoms, molecules, organisms)
│   ├── {ComponentName}/              <-- PascalCase Folder
│   │   ├── {ComponentName}.component.tsx  <-- UI Implementation
│   │   ├── use{ComponentName}.ts          <-- Co-located Logic Hook (if needed)
│   │   └── index.ts                       <-- Barrel export

## 6. Implementation Template

`File: src/components/molecules/ProfileCard/index.ts`

```typescript
export * from './ProfileCard.component';
```

`File: src/components/molecules/ProfileCard/useProfileCard.ts`

```typescript
// Logic only. No UI rendering.
import { useState } from 'react';

export const useProfileCard = () => {
  // State and effects here
  return { ... };
};
```

`File: src/components/molecules/ProfileCard/ProfileCard.component.tsx`

```typescript
// UI only. Logic imported via hook.
import { useProfileCard } from './useProfileCard';

export const ProfileCard = () => {
  const { data } = useProfileCard();
  
  return (
    // JSX
  );
};
```