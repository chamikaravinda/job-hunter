# System Architecture Document

This document defines the high-level architecture, data models, and service interfaces for the **Job Hunter** project.

---

## 1. High-Level Architecture

The application is structured as a full-stack Next.js application using the App Router. The backend is integrated directly into Next.js through API Routes, communicating with MongoDB for persistence and external APIs for job retrieval.

```mermaid
graph LR
    User[Client Browser] <-->|HTTP / React| NextJS[Next.js App Router]
    NextJS <-->|Mongoose| MongoDB[(MongoDB Database)]
    NextJS -->|HTTPS Requests| RapidAPI[RapidAPI: LinkedIn Jobs API]
```

### Components
- **Client (Frontend)**: React, Tailwind CSS, and shadcn/ui components. Uses client-side state for interactivity (dismissing jobs, marking applied) and triggers API calls.
- **Server (Backend/API)**: Next.js API Routes (`/api/jobs`, `/api/keywords`).
- **Database Layer**: MongoDB storing job postings (and their statuses), search keywords, and user configurations.
- **Job Integration Layer**: Service class wrapping external API calls.

---

## 2. Technology Stack

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Frontend Framework** | Next.js (React) | Combined server-side rendering and client-side page transitions, unified routing. |
| **Styling** | Tailwind CSS | Utility-first CSS for fast styling and responsiveness. |
| **Component Library** | shadcn/ui | Premium, accessible components built on Radix UI and Tailwind CSS. |
| **Database** | MongoDB | Document-oriented storage, highly suitable for polymorphic/semi-structured job listing objects. |
| **ORM / Client** | Mongoose | Mongoose schemas provide validation and clean modeling on top of MongoDB. |
| **Job Search API** | RapidAPI (LinkedIn Jobs API) | Standardized JSON output for LinkedIn jobs, bypassing bot protections. |

---

## 3. Data Models (Schemas)

### 3.1 Job Schema (`jobs` collection)
Represents a job listing fetched from any platform.

```typescript
interface IJob {
  _id: string;            // MongoDB object ID
  jobId: string;          // Original ID from the platform (e.g. LinkedIn job ID)
  title: string;          // Job title
  company: string;        // Company name
  location: string;       // Location description
  url: string;            // Direct URL to original job listing
  description: string;    // Raw description or snippet
  source: 'linkedin' | 'foundit' | 'indeed'; // Platform source
  postedAt: Date;         // Date job was posted (extracted from API)
  keywordsMatched: string[]; // List of keywords that matched this job
  status: 'new' | 'applied' | 'dismissed'; // Application tracking status
  appliedAt?: Date;       // Timestamp when job was marked as applied
  dismissedAt?: Date;     // Timestamp when job was dismissed
  userId?: string;        // Reference to User ID (added in Phase 3)
  createdAt: Date;        // Database creation timestamp
  updatedAt: Date;        // Database update timestamp
}
```

### 3.2 Keyword Schema (`keywords` collection)
Represents the user's active search keywords.

```typescript
interface IKeyword {
  _id: string;            // MongoDB object ID
  phrase: string;         // Search query phrase (e.g. "NextJS Developer")
  location: string;       // Search location (e.g. "United States")
  userId?: string;        // Reference to User ID (added in Phase 3)
  createdAt: Date;
}
```

---

## 4. Job Retrieval Interface (Provider Pattern)

To support scaling from LinkedIn (Phase 1) to Foundit and Indeed (Phase 2), we will define an abstract search provider structure.

```typescript
export interface JobSearchResult {
  jobId: string;
  title: string;
  company: string;
  location: string;
  url: string;
  description: string;
  postedAt: Date;
  source: 'linkedin' | 'foundit' | 'indeed';
}

export interface IJobSearchProvider {
  searchJobs(keyword: string, location: string): Promise<JobSearchResult[]>;
}
```

### Flow of Job Fetching
1. User clicks **"Refresh Jobs"** or a cron job executes.
2. The server queries the database for all active `keywords`.
3. For each keyword, the `JobSearchService` maps over registered `IJobSearchProvider` instances (e.g., `LinkedInJobsProvider`).
4. Results are merged, checked against existing jobs in the database (to avoid duplicates or re-fetching dismissed jobs), and saved to MongoDB.
5. The dashboard is refreshed with the new entries.
