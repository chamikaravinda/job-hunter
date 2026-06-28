# Feature F1: Project Initialization & Database Setup

## 1. Overview
This feature initializes the boilerplate project for **Job Hunter** using Next.js (App Router), sets up Tailwind CSS and the custom Midnight glassmorphic styling tokens, initializes the `shadcn/ui` config, and sets up a robust connection manager to MongoDB using Mongoose.

---

## 2. Technical Design

### 2.1 Dependencies
We will install the following packages:
- **Core Database**: `mongoose`
- **UI & Iconography**: `lucide-react`, `clsx`, `tailwind-merge`, `class-variance-authority`
- **Component Setup**: `tailwindcss-animate`

### 2.2 Configurations

#### Next.js Configuration (`next.config.mjs` / `next.config.js`)
Configured with strict react mode.

#### Components Configuration (`components.json`)
The `shadcn` initialization settings:
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "app/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

#### Tailwind Configuration (`tailwind.config.js` or `tailwind.config.ts`)
Updated to include custom dark mode tokens (`bg-base`, `bg-surface`, `violet-accent`, `indigo-accent`, `border-glass`) and animation extensions.

#### Globals Stylesheet (`app/globals.css`)
Injected with root variables mapping to our design system:
```css
@layer base {
  :root {
    --background: 224 71% 4%;
    --foreground: 210 40% 98%;
    --card: 224 71% 7%;
    --card-foreground: 210 40% 98%;
    --border: 224 100% 100% / 0.08;
    --primary: 263 90% 51%;
    --primary-foreground: 210 40% 98%;
    --accent: 245 58% 51%;
    --accent-foreground: 210 40% 98%;
    --destructive: 347 77% 50%;
    --destructive-foreground: 210 40% 98%;
  }
}
```

### 2.3 Database Utility & Schemas

#### Mongoose Client (`lib/db.ts`)
Establishes a cached connection pool to MongoDB to prevent rapid connection exhaustion in serverless server functions.
```typescript
import mongoose from 'mongoose';

const MONGODB_URI = process.env.MONGODB_URI;

if (!MONGODB_URI) {
  throw new Error('Please define the MONGODB_URI environment variable inside .env.local');
}

let cached = (global as any).mongoose;

if (!cached) {
  cached = (global as any).mongoose = { conn: null, promise: null };
}

async function connectToDatabase() {
  if (cached.conn) return cached.conn;

  if (!cached.promise) {
    cached.promise = mongoose.connect(MONGODB_URI!).then((m) => m);
  }
  cached.conn = await cached.promise;
  return cached.conn;
}

export default connectToDatabase;
```

#### Job Model (`models/Job.ts`)
Mongoose Model mapped from `IJob` matching the spec in `docs/architecture.md`.

#### Keyword Model (`models/Keyword.ts`)
Mongoose Model mapped from `IKeyword`.

---

## 3. Implementation Steps

1. **Next.js Initialization**:
   - Run `npx create-next-app --help` to verify the creation options.
   - Run `npx -y create-next-app@latest ./ --ts --tailwind --eslint --app --src-dir=false --import-alias=@/*` to create the project in the workspace root in non-interactive mode.
2. **Install Mongoose**:
   - Run `npm install mongoose`
3. **Configure Tailwind and Globals**:
   - Inject the design tokens into `tailwind.config.js` and `app/globals.css`.
4. **Configure shadcn/ui**:
   - Add the `components.json` manually or run `npx shadcn-ui@latest init` to setup the file, configuring the path aliases properly.
5. **Set up Mongoose Client and Schemas**:
   - Create `lib/db.ts`.
   - Create `models/Job.ts` and `models/Keyword.ts`.
6. **Set up Connection Test Route**:
   - Create a test API route `app/api/test-db/route.ts` that triggers `connectToDatabase()` and checks connection success.

---

## 4. Verification Plan

### Automated Tests
- Write a simple TypeScript verification script in `scripts/test-db.ts` to query DB connection status and execute it using `npx tsx scripts/test-db.ts`.

### Manual Verification
- Start Next.js server locally (`npm run dev`).
- Call `GET http://localhost:3000/api/test-db` using a browser/curl and verify it returns `{ success: true, status: "connected" }`.
