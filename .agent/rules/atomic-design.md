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
src/
├── components/                       <-- UI & Logic Only
│   ├── {atomic-level}/               <-- (atoms, molecules, organisms)
│   │   ├── {ComponentName}/          <-- PascalCase Folder
│   │   │   ├── {ComponentName}.component.tsx
│   │   │   ├── use{ComponentName}.ts
│   │   │   └── index.ts
│   │   └── ...
│
└── stories/                          <-- Centralized Storybook Files
    ├── {atomic-level}/               <-- Mirror the component hierarchy
    │   ├── {ComponentName}.stories.tsx
    │   └── ...
```

## 6. Storybook & Documentation Strategy
- Location: All story files must be created in src/stories/{atomic-level}/.
- Organization: The internal title property in Meta MUST mirror the Atomic Design folder structure.
- Import Strategy: Use absolute imports (e.g., @/components/...) to reference the components being tested.
- Format: Use Component Story Format 3 (CSF3) with Meta and StoryObj.
  - Example: title: 'Molecules/ProfileCard' (NOT just 'ProfileCard').
- Content Requirements:
  - Enable tags: ['autodocs'] for auto-generated docs.
  - Provide a Default story.
  - Provide specific variants for component states (e.g., Loading, Error, Mobile, Desktop) if applicable.
  - Mock all necessary props; do not rely on external API calls within stories.

## 7. Implementation Template

### Component Index
`File: src/components/molecules/ProfileCard/index.ts`
```typescript
export * from './ProfileCard.component';
```

### Logic (Hook)
`File: src/components/molecules/ProfileCard/useProfileCard.ts`
```typescript
// Logic only. No UI rendering.
import { useState } from 'react';

export const useProfileCard = () => {
  // State and effects here
  return { ... };
};
```

### UI Component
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

### Storybook (Centralized)
`File: src/stories/molecules/ProfileCard.stories.tsx`
```typescript
import type { Meta, StoryObj } from '@storybook/react';
// ⚠️ Rule: Use absolute path for import
import { ProfileCard } from '@/components/molecules/ProfileCard'; 

const meta = {
  title: 'Molecules/ProfileCard', // 👈 Matches atomic level
  component: ProfileCard,
  parameters: {
    layout: 'centered',
  },
  tags: ['autodocs'],
} satisfies Meta<typeof ProfileCard>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: {
    userId: 'user-123',
  },
};
```