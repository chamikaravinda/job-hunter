# Phase 1 UI and Service Design Specification

This document details the interface layout, mockups, user flows, and API specs for **Phase 1: LinkedIn Search & Dashboard**.

---

## 1. User Interface Layout

The dashboard uses a 2-column layout:
- **Left Column (Sidebar - 300px wide)**: Keyword configuration and navigation tabs.
- **Right Column (Main Content Area - Flex-1)**: Main job search results feed and action controls.

```
+--------------------------------------------------------------------------+
|  JOB HUNTER (Logo)                       [Refresh Jobs Button (Glow)]    |
+--------------------------------------------------------------------------+
|  [Sidebar]                  |  [Main Feed]                               |
|  * Keywords                 |  Search Results: "NextJS React Developer"  |
|    - [Next.js] (4 jobs)     |                                            |
|    - [React]   (12 jobs)    |  +--------------------------------------+  |
|    - [+ Add Keyword]        |  | React Developer (LinkedIn)           |  |
|                             |  | Stripe - Remote                      |  |
|  * Filter Options           |  | Matched: "React", "Next.js"          |  |
|    - [x] Show New           |  |                                      |  |
|    - [ ] Show Applied       |  | [View Post]  [Mark Applied]  [Dismiss]|  |
|    - [ ] Show Dismissed     |  +--------------------------------------+  |
|                             |  | Full Stack Engineer (LinkedIn)       |  |
|                             |  | Vercel - Remote                      |  |
|                             |  | Matched: "Next.js"                   |  |
|                             |  |                                      |  |
|                             |  | [View Post]  [Mark Applied]  [Dismiss]|  |
|                             |  +--------------------------------------+  |
+--------------------------------------------------------------------------+
```

### Components
1. **Keyword Input & Pills**: A field in the sidebar to add new keywords. Active keywords display as glowing pills with a delete option.
2. **Sync Status Monitor**: A visual progress/loading bar showing active queries when fetching jobs from LinkedIn (via RapidAPI).
3. **Job Card**:
   - Left side: Role title, company avatar/placeholder, company name, location, and post date.
   - Middle: Badge list of keywords that triggered the match.
   - Right side (Actions):
     - **"View Post"**: Opens the LinkedIn job link in a new tab.
     - **"Mark Applied"**: Submits a state change, moves job to the "Applied" tab/history.
     - **"Dismiss"**: Icon button (trash/cross) to remove the card from the dashboard with a fade-out animation.

---

## 2. API Endpoints Spec

All APIs are housed in Next.js API Routes (using the App Router).

### 2.1 `/api/keywords`
- **`GET`**: Retrieve list of active search keywords.
- **`POST`**: Create a new keyword entry.
  - Body: `{ phrase: string, location: string }`
- **`DELETE`**: Delete a keyword by ID.
  - Query: `?id=keyword_id`

### 2.2 `/api/jobs`
- **`GET`**: Fetch jobs stored in MongoDB.
  - Query parameters:
    - `status`: `'new' | 'applied' | 'dismissed'` (default is `new`).
    - `keywordId`: filter by specific keyword matches.
- **`PATCH`**: Update job tracking status.
  - Body: `{ jobId: string, status: 'applied' | 'dismissed' | 'new' }`

### 2.3 `/api/jobs/sync`
- **`POST`**: Triggers a synchronization cycle with the RapidAPI LinkedIn Jobs endpoint.
  - Processes:
    1. Fetches active keywords from MongoDB.
    2. Calls the RapidAPI LinkedIn Jobs Search endpoint for each keyword + location combination.
    3. Transforms responses into the consolidated `Job` format.
    4. Upserts new jobs into MongoDB (existing entries match by unique platform `jobId` and are ignored to preserve user status states).
  - Returns: `{ success: true, newJobsAdded: number }`

---

## 3. RapidAPI Integration Service

We will target a popular, stable LinkedIn Jobs endpoint on RapidAPI (e.g., `linkedin-jobs-search` or `linkedin-jobs-scraper`).

### 3.1 API Client Configuration
- **Host**: `linkedin-jobs-search.p.rapidapi.com` (or equivalent verified endpoint).
- **Required Headers**:
  - `x-rapidapi-key`: Stored in `.env.local` as `RAPIDAPI_KEY`.
  - `x-rapidapi-host`: Stored in `.env.local` as `RAPIDAPI_HOST`.

### 3.2 Request Schema
```typescript
{
  method: 'POST',
  url: 'https://linkedin-jobs-search.p.rapidapi.com/search-jobs',
  headers: {
    'content-type': 'application/json',
    'x-rapidapi-key': process.env.RAPIDAPI_KEY,
    'x-rapidapi-host': process.env.RAPIDAPI_HOST
  },
  data: {
    search_terms: keyword, // e.g. "React Developer"
    location: location,    // e.g. "Remote, US"
    page: "1"
  }
}
```

### 3.3 Response Adapter
The service will convert raw RapidAPI responses to matches of the `IJob` structure. A mapping layer ensures details like company name, listing URL, title, and date are standard across Phase 1 (LinkedIn) and future Phase 2 (Foundit/Indeed) providers.
