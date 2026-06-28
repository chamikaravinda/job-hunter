# Project Coding Standards

This document establishes the code quality, formatting, and structural standards for the **Job Hunter** repository.

---

## 1. General JavaScript/TypeScript Guidelines

1. **Strict TypeScript**:
   - Do not use `any`. Always declare explicit interfaces and types.
   - If an API output structure is dynamic, define a partial schema or use `Record<string, unknown>`.
2. **Naming Conventions**:
   - **Files**: `kebab-case` for general source files (e.g. `job-search-provider.ts`). For React components, use `PascalCase` matching the component name (e.g. `JobCard.tsx`).
   - **Variables/Functions**: `camelCase` (e.g. `fetchJobs`).
   - **Types/Interfaces**: `PascalCase` prefixed with `I` for interfaces (optional, but consistent) or standard naming (e.g. `interface IJob`).
   - **Constants/Enums**: `UPPER_SNAKE_CASE` (e.g. `MAX_RETRIES`).
3. **Immutability**:
   - Default to `const`. Use `let` only where re-assignment is required.
   - Avoid direct mutations. Use spread operators (`...`) to create updated copies.

---

## 2. React Components & Hooks

1. **Component Design**:
   - Use functional components defined with TypeScript arrow functions.
   - Keep components small and focused on a single responsibility.
   - Destructure component props at the parameter level.
2. **State Management**:
   - Use `useState` and `useReducer` for local component state.
   - Use React Context only for global features like Themes or Auth.
   - Keep state as close to where it's used as possible (avoid unnecessary prop drilling).
3. **Hooks**:
   - Place all custom hook files under a `hooks/` directory.
   - Memoize expensive operations with `useMemo` and event handlers with `useCallback` when passing to complex child components.

---

## 3. Next.js App Router & Architecture

1. **Server vs. Client Components**:
   - Default to Server Components (`page.tsx`, layouts) to maximize loading speeds and SEO.
   - Use Client Components (with `"use client"` directive) only when interactivity is required (forms, hooks, state, browser event handlers).
2. **API Routes**:
   - Write API route handlers in `app/api/[route]/route.ts`.
   - Always return standard JSON responses from APIs:
     ```typescript
     // Success
     return NextResponse.json({ success: true, data }, { status: 200 });

     // Error
     return NextResponse.json({ success: false, error: 'Detailed error message' }, { status: 400 });
     ```
   - Always encapsulate database logic or external API calls inside try/catch blocks within route handlers.

---

## 4. Styling (Tailwind CSS) & shadcn/ui

1. **Tailwind Class Organization**:
   - Keep classes readable by placing layout first, then flex/grid details, then sizing/margins, then typography/colors, and finally interactive/hover modifications.
   - Use `cn()` helper from shadcn (`lib/utils.ts`) to merge conditional styles dynamically.
2. **shadcn/ui Usage**:
   - Install shadcn components as needed (using `npx shadcn-ui@latest add [component-name]`).
   - Customize components inside the created `components/ui/` folder directly rather than wrapping them in custom components. Do not modify original library parameters unnecessarily.

---

## 5. Performance and Optimization (Vercel Best Practices)

1. **Eliminate Waterfalls**:
   - Start promises early and await them late. If multiple independent operations are needed, use `Promise.all()` (e.g., fetching jobs and keywords simultaneously).
   - Use React `<Suspense>` boundaries to stream UI chunks to prevent blocked renders.
2. **Bundle Optimization**:
   - Avoid barrel files. Import components and utilities directly from their files to prevent bundle bloating.
   - Use dynamic imports (`next/dynamic`) for large component structures that load conditionally or on user interaction.
3. **Data Serialization**:
   - Keep Server Component props minimal. Minimize data passed from Server Components to Client Components to reduce the size of the initial HTML response.
4. **Rendering & Re-renders**:
   - Derive state during rendering rather than inside `useEffect` where possible to avoid redundant re-renders.
   - Check cheap, synchronous boolean conditions before performing expensive async operations or fetches.

