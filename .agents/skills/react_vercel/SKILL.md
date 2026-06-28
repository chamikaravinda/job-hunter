---
name: react-vercel-guide
description: Guidelines and best practices for Next.js (App Router), React Server Components, and Vercel-optimized deployments.
---

# React & Vercel Agent Skill Guide

This skill outlines coding rules and architectural requirements for developing with React and deploying on Vercel.

---

## 1. React Server Components (RSC) vs. Client Components

Next.js App Router uses Server Components by default.
- **RSC (Server-side)**: Use for data fetching, static page generation, and backend service connections (e.g. connecting to MongoDB). Keeps credentials and scraper integrations secure.
- **Client Components (Client-side)**: Use ONLY for active interactive elements that utilize React hooks (`useState`, `useEffect`, `useContext`, `useRef`) or standard browser APIs. Mark files with `"use client"` at the very top.

---

## 2. API Routes & Data Fetching

- Implement Route Handlers in `app/api/.../route.ts` using standard Next.js `NextResponse` helpers.
- Use `revalidatePath` or `revalidateTag` from `next/cache` to purge server cache when modifications (such as updating job status or synchronizing new jobs) occur.
- When performing mutations on the frontend, use standard React Server Actions where applicable, or perform fetch requests to custom API routes.

---

## 3. Deployment and Vercel Optimizations

- **Environment Variables**: Never commit credentials (`.env.local`). Always read secret tokens using `process.env.VARIABLE_NAME`. Add variables in Vercel's project dashboard settings.
- **Serverless Runtimes**: Keep routes on Node.js runtime for MongoDB connectivity. If lightweight scraper APIs are deployed, consider the Edge runtime only if libraries are compatible.
- **Build Checks**: Always run `npm run build` locally to identify lint errors or TypeScript compilation bugs before committing or proposing deployment commands.
