# Meta Ad Library DTC Ad Analysis Tool - Implementation Plan

## Project Overview
Build a Node.js application that scrapes top-performing DTC brand ads from Meta Ad Library, analyzes them with AI, and provides powerful filtering and management features.

---

## Phase 1: Project Foundation (Prompts 1-3)

### Task 1.1: Project Initialization
- Create `package.json` and install dependencies (express, sqlite3, dotenv, etc.)
- Create project directory structure: `/db`, `/views`, `/public`, `/routes`
- Set up Express server (`server.js`)
- Create `.env.example` and `.gitignore`

### Task 1.2: Database Design
- Create SQLite database initialization script (`db/init.js`)
- Design `brands` table: id, name, meta_library_url, created_at
- Design `ads` table: id, brand_id, archive_id, headline, body, cta, media_url, media_type, impressions, rank, is_bookmarked, ai_tags (JSON), created_at
- Add indexes for query optimization

### Task 1.3: Frontend Foundation
- Create `views/index.html` using Tailwind CSS CDN
- Implement Meta Ad Library branded theme (blue color scheme)
- Create Tab switching component (Ads / Brands / Bookmarks)
- Add responsive layout

---

## Phase 2: Brand Management (Prompts 2-3)

### Task 2.1: Brand API Endpoints
- `POST /api/brands` - Add new brand
- `GET /api/brands` - Get all brands
- `PUT /api/brands/:id` - Update brand
- `DELETE /api/brands/:id` - Delete brand
- Add URL validation (ensure valid Meta Ads Library URL)

### Task 2.2: Brand Management UI
- Brand list table component
- Add/Edit brand modal
- Delete confirmation prompt
- Form validation and error messages
- Client-side JavaScript for CRUD operations

---

## Phase 3: Apify Scraping Integration (Prompt 4)

### Task 3.1: Apify API Integration
- Create `services/apify.js` module
- Implement `startScrapeJob(pageId)` - Start scrape task
- Implement `checkJobStatus(runId)` - Check task status
- Implement `getResults(runId)` - Get scrape results
- Use Apify Actor: `JJghSZmShuco4j9gJ`

### Task 3.2: Scraping API Endpoints
- `POST /api/scrape/:brandId` - Start brand scrape
- `GET /api/scrape/status/:runId` - Get scrape status
- `GET /api/scrape/results/:runId` - Get scrape results

### Task 3.3: Scraping UI
- Add "Scrape" button to each brand
- Implement polling mechanism to check scrape status
- Display scrape progress (loading spinner)
- Show success notification on completion

---

## Phase 4: Ad Display & Storage (Prompts 5-6)

### Task 4.1: Ad Display UI
- Implement 9:16 vertical ad card grid layout
- Display thumbnail, brand name, headline, media type badge
- Ad detail modal (full image/video, copy, CTA, Meta link)
- Video playback support

### Task 4.2: Ad Deduplication System
- **Pass 1**: Dedupe by `archive_id` (exact duplicates)
- **Pass 2**: Dedupe by `media_url` (same creative, different ID)
- **Pass 3**: Dedupe by `headline` within brand (A/B test variations)
- Sort by impressions, keep top 10 unique ads

### Task 4.3: Ad Storage API
- `POST /api/ads/import` - Import scrape results and deduplicate
- `GET /api/ads` - Get ad list (with filters and pagination)
- Preserve bookmarked ads (even if not in top 10)

---

## Phase 5: Filtering & Sorting (Prompts 7-9)

### Task 5.1: Brand Filter
- Multi-select dropdown component
- Brand search functionality
- "Select All" / "Clear All" buttons
- Display selected brands as removable pills

### Task 5.2: Media Type & Sort
- Media type filter: Video / Image
- Sort options:
  - "Top Ranked" (default when viewing single brand)
  - "Newest First" (default when viewing multiple brands)
  - "Oldest First"
- Dynamic default sort switching

### Task 5.3: Infinite Scroll Pagination
- Load 50 ads at a time
- Detect scroll to bottom
- Display loading spinner
- "No more ads" message
- Server-side pagination API: `GET /api/ads?offset=X&limit=50`

---

## Phase 6: Bookmark Feature (Prompt 10)

### Task 6.1: Bookmark API
- `POST /api/ads/:id/bookmark` - Toggle bookmark status
- `GET /api/ads/bookmarked` - Get bookmarked ads
- Update `ads.is_bookmarked` field

### Task 6.2: Bookmark UI
- Bookmark icon on ad cards (toggleable)
- "Bookmarks" tab
- Display bookmarked ads
- Protect bookmarked ads from deletion during scrape

---

## Phase 7: AI Analysis (Prompts 11-13)

### Task 7.1: Gemini API Integration
- Create `services/gemini.js` module
- Implement image/video upload to Gemini 2.5 Pro
- Implement `analyzeAdCreative(ad)` function
- Handle API errors and retry logic

### Task 7.2: AI Tag Taxonomy
Define 5 dimensions:
- **Asset Type**: UGC, High Production, Static Image, Animation, Screen Recording, Stock Footage
- **Visual Format**: Talking Head, Product Demo, Unboxing, Before/After, Lifestyle, Testimonial, Tutorial, Text Overlay, Split Screen
- **Messaging Angle**: Problem/Solution, Social Proof, FOMO, Aspiration, Educational, Comparison, Emotional Story, Authority/Expert
- **Hook Tactic**: Pattern Interrupt, Question, Bold Claim, Curiosity Gap, Call Out, Shocking Statement, Relatable Scenario
- **Offer Type**: Percentage Off, Free Shipping, BOGO, Free Trial, Bundle Deal, Limited Time, No Offer

### Task 7.3: AI Analysis API
- `POST /api/ads/:id/analyze` - Trigger AI analysis
- Store results in `ads.ai_tags` (JSON field)
- Display analysis progress

### Task 7.4: AI Tag Filtering UI
- Expandable AI tag filter dropdown
- Show 5 categories with checkboxes
- Support multi-select across categories
- Display selected AI tags as removable pills
- Server-side filtering logic (with pagination support)

---

## Phase 8: Batch Operations & Polish (Prompts 14-16)

### Task 8.1: Batch Scraping
- "Scrape All" button
- Confirmation modal (warn about Apify credits)
- Sequential scraping of all brands
- Display progress and summary

### Task 8.2: UI Polish
- Toast notification component (success/error)
- Button loading states
- Modal ESC key and click-outside to close
- Settings modal placeholder

### Task 8.3: Deployment Preparation
- Read PORT from environment variable (default 3001)
- Create `.env.example`:
  ```
  APIFY_TOKEN=your_apify_token
  GEMINI_API_KEY=your_gemini_api_key
  PORT=3001
  ```
- Clean up console.log statements
- Ensure `db/` folder persistence
- Add error handling middleware
- Add simple README.md

---

## Tech Stack

**Backend:**
- Node.js + Express
- SQLite3
- Apify SDK
- Google Generative AI (Gemini)

**Frontend:**
- Vanilla JavaScript (no framework)
- Tailwind CSS (CDN)
- Fetch API

**Deployment:**
- Replit compatible
- Environment variable configuration

---

## Estimated Workload
- **Phase 1-2**: Brand management foundation (~2 hours)
- **Phase 3-4**: Scraping & ad display (~3 hours)
- **Phase 5-6**: Filtering & bookmarks (~2 hours)
- **Phase 7**: AI analysis (~2 hours)
- **Phase 8**: Polish & deployment (~1 hour)

**Total**: ~10 hours development time

---

## Dependencies to Install

```bash
npm install express sqlite3 dotenv
npm install apify-client
npm install @google/generative-ai
```

---

## Environment Variables Required

```env
APIFY_TOKEN=your_apify_token_here
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3001
```

---

## Database Schema

### brands table
```sql
CREATE TABLE brands (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  meta_library_url TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### ads table
```sql
CREATE TABLE ads (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  brand_id INTEGER NOT NULL,
  archive_id TEXT,
  headline TEXT,
  body TEXT,
  cta TEXT,
  media_url TEXT,
  media_type TEXT,
  impressions INTEGER,
  rank INTEGER,
  is_bookmarked INTEGER DEFAULT 0,
  ai_tags TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (brand_id) REFERENCES brands(id) ON DELETE CASCADE
);

CREATE INDEX idx_brand_id ON ads(brand_id);
CREATE INDEX idx_is_bookmarked ON ads(is_bookmarked);
CREATE INDEX idx_archive_id ON ads(archive_id);
```

---

## Next Steps

1. Review this implementation plan
2. Confirm approach and make any adjustments
3. Begin Phase 1 implementation
4. Iterate through each phase sequentially
5. Test thoroughly at each phase
6. Deploy to Replit

---

_This plan follows the 16 prompts provided and structures them into logical implementation phases._
