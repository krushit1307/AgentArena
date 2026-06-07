# Nazar Frontend Integration Checklist

Since the backend is currently under development by the backend team, we need to divide the frontend tasks into two phases: **Phase 1 (Before Backend is Ready)** and **Phase 2 (After Backend is Ready)**.

---

## Phase 1: What to do BEFORE Backend Implementation

While waiting for the backend team, you can prepare the UI so that integration will be a simple "plug-and-play" process.

### 1. Update Mock Data & Types
Add the missing fields to `src/data/mockData.ts` so your UI components can be built to handle them now.
- **Competitor Detail:** Add dummy data for `pattern_insight` (string) and `threat_over_time` (array of objects with date and score).
- **Competitor Summary:** Add a `sparkline` array (6 integers) to the `Competitor` type to represent a 6-week history.
- **Metrics:** Create a new mock object for Dashboard header metrics (`total_signals`, `active_competitors`, `high_threats_week`, `new_recommendations`, and their week-over-week deltas).

### 2. Build the Missing UI Components
- **RAG Chat Panel (Crucial for Demo):** 
  - Build the chat interface (a sidebar or full page).
  - Add the **Memory Toggle** (`use_memory`). 
  - Render a mock conversation where the AI responds with cited sources (Date, Competitor, Score).
- **Dashboard Additions:**
  - Build the Metric cards for the top of the dashboard.
  - Add the **"Run Live Collection"** button. Tie it to a mock loading state for now.
- **Competitor Detail Page Updates:**
  - Add a UI block at the top for the "Pattern Insight" AI summary.
  - Integrate a line chart library (like Recharts) to render the `threat_over_time` chart.
  - Integrate a simple sparkline chart on the overview competitor cards.
- **Action Center Updates:**
  - Hook up "Implement" and "Dismiss" buttons on recommendation cards so they update the local mock state (e.g., remove the card from the list).

---

## Phase 2: What to do AFTER Backend Implementation

Once the backend team gives you the live URL and confirms the endpoints are working, perform the following steps to swap out the mock data for the real API.

### 1. Environment & Config
- [ ] Ask the backend team for the API URL and add it to a `.env` file (e.g., `VITE_API_BASE_URL=http://localhost:8000`).
- [ ] If you experience CORS errors locally, configure a proxy in `vite.config.ts`.

### 2. API Layer Migration (`src/lib/api.ts`)
Replace the simulated delays (`wait()`) returning `mockData` with actual `fetch` or `axios` calls.

**Crucial Backend Rule:** The backend returns `snake_case` fields (e.g., `threat_score`, `signal_type`), but your UI uses `camelCase` (e.g., `threat`, `type`).
- **Solution:** Write mapping functions in `api.ts` that fetch the `snake_case` JSON and convert it into your existing `camelCase` TypeScript interfaces. This saves you from having to rewrite your UI components.

### 3. Hook up the Endpoints
Map your frontend functions to these real endpoints:
- [ ] `GET /api/competitors` -> Map to `listCompetitors()`
- [ ] `GET /api/competitors/{id}` -> Map to `getCompetitor(id)`
- [ ] `GET /api/signals` -> Map to `listSignals()`
- [ ] `GET /api/recommendations` -> Map to `listRecommendations()`
- [ ] `GET /api/metrics` -> Call this to populate the dashboard metrics header.
- [ ] `POST /api/recommendations/{id}/status` -> Call this when clicking "Implement" or "Dismiss".
- [ ] `POST /api/collect/run` -> Call this when clicking the "Run Live Collection" button.
- [ ] `POST /api/chat` -> Wire this up to your new Chat UI. Pass `{ question, use_memory }` and display the `answer` and `sources` returned.

### 4. Integration Testing & Cleanup
- [ ] Verify the Chat memory toggle visually changes the answer you get from the backend.
- [ ] Verify the "Run Live Collection" button successfully triggers a backend update.
- [ ] **Delete `src/data/mockData.ts`** once all data is flowing successfully from the real backend.
