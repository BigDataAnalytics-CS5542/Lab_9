# Lab 9 Plan — Application and Deployment Enhancement

**Chosen Areas:**
- **Area B:** System Evaluation and Monitoring (metrics dashboard)
- **Area D:** Deployment and System Stability (Railway)

**Project:** snowflake-research-assistant
**Team:** Rohan Ashraf Hashmi, Kenneth Kakie, Blake Simpson

---

## Railway Collaboration Approach

Rohan owns the Railway project and is the only one who needs Railway dashboard access. The repo is connected to Railway with **auto-deploy on push** enabled — when Kenneth or Blake push to the GitHub repo, Railway automatically redeploys. No team plan or shared Railway accounts needed.

- **Rohan:** Creates the Railway project, configures env vars, manages deployment settings
- **Kenneth & Blake:** Push code to GitHub as normal. Railway picks up changes automatically.
- **Env var changes:** If Kenneth or Blake need an env var added or changed, they ask Rohan to update it in the Railway dashboard

---

## Engineer 1: Rohan — Deployment (Railway)

Rohan handles deploying the full application to Railway, following the same pattern used in Lab 4.

### Tasks

1. **Create Railway project** with two services:
   - `backend` — FastAPI (uvicorn, port from `$PORT`)
   - `frontend` — Streamlit (port from `$PORT`)

2. **Add deployment config files** to the repo:
   - `railway.json` at project root for the FastAPI backend
   - `frontend/railway.json` for the Streamlit frontend
   - `Procfile` for each service (or use `railway.json` start commands)

3. **Configure environment variables** in Railway dashboard:
   - `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_USER`, `SNOWFLAKE_PASSWORD`
   - `SNOWFLAKE_WAREHOUSE`, `SNOWFLAKE_DATABASE`, `SNOWFLAKE_SCHEMA`, `SNOWFLAKE_ROLE`
   - `GEMINI_API_KEY`
   - Note: MFA may need to be disabled for the deployed service or switched to key-pair auth — investigate and document the approach taken

4. **Update `requirements.txt`** — ensure all dependencies are pinned and complete for a clean install on Railway's Nixpacks builder

5. **Update the frontend** to use the Railway backend URL instead of `localhost:3001`:
   - Use an environment variable (e.g., `BACKEND_URL`) so it works both locally and deployed
   - Default to `http://localhost:3001` for local dev

6. **Test the deployed application end-to-end** — verify Snowflake connection, query pipeline, and response rendering all work on Railway

### Deliverables
- Working Railway deployment URLs (frontend + backend)
- `railway.json` and/or `Procfile` committed to the repo
- Brief writeup of deployment steps and any auth changes needed for Snowflake

---

## Engineer 2: Kenneth — Backend Monitoring and Logging

Kenneth implements structured logging and metrics collection in the FastAPI backend so that the dashboard (Engineer 3) has data to display.

### Tasks

1. **Implement `log_metrics_to_snowflake()`** in `evaluation/evaluate.py` (currently a stub):
   - Insert a row into `APP.EVAL_METRICS` for every `/query` request
   - Fields to populate: `LOG_ID` (uuid), `QUESTION`, `GENERATED_RESPONSE`, `CONTEXT_USED`, `RETRIEVAL_MODE`, `CONFIDENCE`, `LATENCY_MS`, `TIMESTAMP`
   - `FAITHFULNESS_SCORE` and `ANSWER_RELEVANCE_SCORE` can remain null for now or be computed with a simple heuristic (e.g., citation count / chunk count)

2. **Add agent reasoning step tracking** to `backend/app.py`:
   - Count the number of tool calls (vector search + graph search) per query
   - Track which tools were called and in what order
   - Add these to the metrics log and the `/query` response:
     ```json
     {
       "tool_calls": ["search_vector_database", "search_knowledge_graph", "search_vector_database"],
       "num_iterations": 3
     }
     ```

3. **Add structured logging** to the backend:
   - Replace `print()` statements with Python `logging` module
   - Log levels: INFO for query lifecycle, WARNING for fallbacks, ERROR for exceptions
   - Include timestamps, query IDs, and latency in log messages

4. **Create a `/metrics` endpoint** on the FastAPI backend:
   - Returns aggregated stats from `APP.EVAL_METRICS`:
     - Total queries served
     - Average latency
     - Average confidence
     - Query count by retrieval mode
     - Queries over time (last 24h, last 7d)
   - This endpoint is what the Streamlit dashboard will call

### Deliverables
- Working `log_metrics_to_snowflake()` that writes to Snowflake on every query
- `/metrics` endpoint returning aggregated stats
- Tool call tracking in `/query` response
- Structured logging throughout the backend

---

## Engineer 3: Blake — Metrics Dashboard (Streamlit)

Blake builds a monitoring and evaluation dashboard into the Streamlit frontend, pulling data from the backend's `/metrics` endpoint and `APP.EVAL_METRICS`.

### Tasks

1. **Add a dashboard page/tab** to `frontend/app.py`:
   - Use `st.tabs()` or `st.sidebar` navigation to separate the chat interface from the dashboard
   - Two views: "Chat" (existing) and "Dashboard" (new)

2. **Summary metrics row** at the top of the dashboard:
   - Use `st.metric()` widgets in columns:
     - Total Queries
     - Average Latency (ms)
     - Average Confidence Score
     - Total Papers in Corpus (from `/papers` count)

3. **Query latency chart:**
   - Line or bar chart showing latency per query over time
   - Use `st.line_chart()` or `st.bar_chart()` with data from `/metrics`

4. **Agent tool usage breakdown:**
   - Show how often each tool (vector search vs knowledge graph) is called
   - Pie chart or bar chart using `st.pyplot()` or Streamlit's native charts

5. **Recent queries log:**
   - Table showing the last N queries with: timestamp, question (truncated), confidence, latency, retrieval mode
   - Pulled from `/metrics` or `/history`

6. **Confidence distribution:**
   - Histogram of confidence scores across all logged queries
   - Helps visualize how reliable the system's responses are

7. **Improve existing chat UI** (minor polish):
   - Display the number of agent iterations and tool calls for each response (using the new fields from Engineer 2)
   - Better formatting for the citation panel

### Deliverables
- Dashboard tab in Streamlit with at least 4 metric visualizations
- Integration with Kenneth's `/metrics` endpoint
- Tool call display in chat responses

---

## Timeline

| Day | Rohan (Deployment) | Kenneth (Backend Monitoring) | Blake (Dashboard) |
|-----|-------------------|------------------------------|-------------------|
| 1 | Set up Railway project, add config files, configure env vars | Implement `log_metrics_to_snowflake()`, add structured logging | Set up dashboard tab structure, summary metrics row |
| 2 | Fix Snowflake auth for deployed env, update frontend backend URL | Add tool call tracking, create `/metrics` endpoint | Build charts (latency, tool usage, confidence distribution) |
| 3 | End-to-end testing on Railway, fix issues | Test logging end-to-end, verify data in `APP.EVAL_METRICS` | Connect dashboard to `/metrics`, polish chat UI |
| 4 | Final deploy, get URLs, write deployment section of report | Write monitoring section of report | Test dashboard with live data, write UI section of report |

---

## Deliverables Summary

### Group Report (1-2 pages)
- Application improvements (dashboard, logging, tool tracking)
- Monitoring and evaluation features (metrics collected, visualizations)
- Deployment method (Railway setup, auth approach)
- How this extends the Phase-2 prototype

Include:
- GitHub repo link
- Railway deployment URLs
- Dashboard screenshots

### Individual Reports
Each team member submits their contribution report with commit evidence.
