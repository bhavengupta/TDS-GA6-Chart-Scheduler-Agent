# TDS GA6 Night Chart Scheduler Agent

Automated GitHub Actions watcher for the IITM TDS GA6 Question 2 (*The chart without a CSV*) night assignment. It locks onto Question 2, polls every 25 seconds, extracts exact whole-dollar chart values the moment a window opens, publishes `report.json`, `README.md`, and `extract.txt` at the root of your public output repo, submits the exact commit SHA permalink, and stops automatically once `Best score: 1` is recorded.

## Built-In Reliability & Anti-Failure Layers

1. **Question 2 Scoping & Anti-Hallucination Guards:** Locks polling, chart-link discovery, URL submission, and `Best score: 1` checks strictly inside Question 2's container (auto-expanding it if collapsed). Waits up to 15s for `<svg>`/`<canvas>`/`<img>` rendering, rejects empty/error pages and all-zero payloads, backfills the Assignment ID from the Q2 card or URL if an image-only chart omits it, and auto-invalidates bad scrapes instead of caching them.
2. **Zero-API Deterministic Layer (0 LLM calls):** Intercepts network JSON/CSV/SVG payloads, HTML5 `<canvas>` `fillText`/`strokeText` tooltips, D3 `__data__`, ECharts, Chart.js, Plotly, Highcharts, HTML tables, inline `<script>` data, DOM hover tooltips, and SVG labels.
3. **4-Provider Free-Tier LLM Stack (Anti-`429`):** Captures 1440×900 @ 2x HiDPI screenshots, uses `max_retries=0`, skips text-only models on image-only charts, and applies independent cooldowns (65s for per-minute TPM/RPM or `503` errors; 30m for daily quota exhaustion) across **Google Gemini**, **OpenRouter**, **AI Pipe**, and **Groq**.
4. **Zero-API Emergency Survival Layer + Debug Artifacts:** If all cloud API keys fail simultaneously, falls back to on-runner **Tesseract OCR** and **SVG axis-scale geometry math**, opens an emergency GitHub Issue alert, and uploads a private debug snapshot (`last_chart.png` + `last_diag.json`) to the workflow's **Artifacts** tab.

---

## Important Grading & Privacy Rules (Read First)

* **Keep your watcher repo Private:** Never run this workflow in a Public repository—keep your copy private so debug artifacts and logs stay restricted to your account, and never commit `storage_state.json`, API keys, or tokens.
* **Use your own login session:** Never copy `GA6_STORAGE_STATE` or `GA6_URL` from a classmate. Your `assignment` ID in `report.json` must match your own `@ds.study.iitm.ac.in` account.
* **Do not click "Sign out" while the watcher runs:** Closing browser tabs is fine, but signing out of the exam portal or your IITM Google account revokes the cookies inside `GA6_STORAGE_STATE`.
* **Keep your output repo Public and clean:** `report.json`, `README.md`, and `extract.txt` must live at the **repository root** with zero emails or tokens. The script enforces this automatically via `FORBIDDEN_PATTERNS`.

---

## Setup Guide (5 Minutes, $0 Cost)

### Step 1: Create Your Repositories
1. Click **Use this template → Create a new repository** and set visibility to **Private** (this runs your GitHub Actions watcher).
2. Create a separate **Public** repository (e.g., `your-username/ga6-chart-output`) initialized with a README. This is where the agent pushes `report.json`, `README.md`, and `extract.txt`.

### Step 2: Export Your GA6 Login Session
Run `capture_login.py` locally once, sign into your IITM exam account on the GA6 page until Question 2 finishes loading, and copy the base64 output as `GA6_STORAGE_STATE`.

### Step 3: Gather Free API Keys (Stack All 4 for Best Reliability)
You only need **at least one** LLM key, but adding all four free pools prevents single-provider `429` lockouts:

| Secret Name | Required? | Where to Get It (Free, No Card) | Notes |
|---|---|---|---|
| `GA6_STORAGE_STATE` | **Required** | Output of `capture_login.py` | Base64 Playwright session from **your own** IITM login |
| `GA6_URL` | **Required** | Your GA6 assignment page URL | Exact URL showing Question 2 |
| `PUBLIC_REPO` | **Required** | `your-username/your-public-repo` | Must be **Public**; format `owner/repo` (no `https://github.com/`) |
| `GH_PAT` | **Required** | GitHub Settings → Developer settings → Personal access tokens | Needs write access (`Contents: Read and write` or `repo`) to `PUBLIC_REPO` |
| `GEMINI_API_KEY` | Recommended | [Google AI Studio](https://aistudio.google.com/apikey) | Uses `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.8-flash`, `gemini-4-hydrogen` |
| `OPENROUTER_API_KEY` | Recommended | [OpenRouter Keys](https://openrouter.ai/settings/keys) | Free Vision fallback (`nvidia/nemotron-3.5-super-vl:free` + `openrouter/free`). Set **Credit Limit to Unlimited** and in **Account → Privacy**, enable **Allow free endpoints that train on request data** |
| `GROQ_API_KEY` | Recommended | [Groq Console](https://console.groq.com/keys) | Fast text/DOM JSON fallback (`gpt-oss-120b`, `qwen3.8-27b`, `gpt-oss-20b`) |
| `OPENAI_API_KEY` | Recommended | Your IITM **AI Pipe** token | Uses `gpt-6-luna` via `https://aipipe.org/openai/v1` |

> **Multi-Key Rotation Tip:** Any LLM secret (`GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `OPENAI_API_KEY`) accepts **comma-separated keys** (e.g., `AIzaKey1,AIzaKey2` from separate Google Cloud projects) to multiply your free quota with independent cooldowns.

### Step 4: Add Secrets & Enable Permissions
In your **Private** watcher repository:
1. Go to **Settings → Secrets and variables → Actions → New repository secret** and add all secrets from Step 3.
2. Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions** (required for automatic 5-hour re-dispatch and GitHub Issue alerts).
3. Click **Watch → All Activity** (top-right of your private repo) so GitHub emails you immediately when an Issue opens.

### Step 5: Launch & Verify Startup Logs
1. Open the **Actions** tab → **GA6 Chart Scheduler** → **Run workflow** → **Run workflow**.
2. Open the running job → **watch → Run chart watcher** and confirm all **four** startup lines look healthy:
   ```text
   Session check: ... cookies loaded (0 expired; soonest fixed expiry in ...h on ... IST).
   Configured LLM providers: ['gemini-3.5-flash-lite', 'openrouter/nemotron-3.5-super-vl:free', ...]
   Zero-API Survival Layers: canvas-hook=ON, script/csv/svg-parser=ON, offline-ocr=ON, svg-math=ON
   Q2 container locked: True
   [HH:MM:SS] Closed. Sleeping 25s...
   ```
   *(If `Session check` shows less than 24 hours left before fixed expiry, re-run `capture_login.py` and refresh `GA6_STORAGE_STATE`.)*
3. Leave it running untouched. Every 5 hours it exits with code `42` and chains a fresh run automatically.

---

## Notifications, Debugging & Final Portal Save

* **Solved (`1/1`):** Stops immediately and opens `GA6 Solved: Best score 1/1 achieved`. Open GA6 once when awake to verify `Best score: 1` and click the outer **Check** / assignment **Save** button if your portal requires saving the full assignment.
* **Window missed `1/1`:** Keeps your best score safe on GA6, logs `Q2 grader feedback: ...`, and uploads a `ga6-debug-<run_id>` zip under the workflow run's **Artifacts** section containing `last_chart.png` and `last_diag.json` so you can see exactly what Playwright rendered.
* **Session expired / crash:** Opens a `GA6 Watcher Stopped` Issue. Re-run `capture_login.py`, update `GA6_STORAGE_STATE`, and start a fresh **Run workflow**.
