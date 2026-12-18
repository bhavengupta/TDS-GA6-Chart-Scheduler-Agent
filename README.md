# TDS GA6 Night Chart Scheduler Agent

Automated GitHub Actions watcher for the IITM TDS GA6 Question 2 night chart assignment. It polls GA6 every 25 seconds, extracts exact whole-dollar chart values the moment a window opens, publishes `report.json`, `README.md`, and `extract.txt` at the root of your public output repo, submits the exact commit SHA permalink, and stops automatically once `Best score: 1` is recorded.

## How It Avoids `429` Errors & Missed Windows

1. **Zero-API Deterministic Layer (runs first, 0 LLM calls):** Captures network JSON/CSV payloads, HTML5 `<canvas>` `fillText`/`strokeText` tooltips, D3 `__data__`, ECharts, Chart.js, Plotly, Highcharts, HTML tables, inline `<script>` data, DOM hover tooltips, and SVG labels.
2. **4-Provider Free-Tier LLM Stack (anti-`429`):** Uses `max_retries=0`, per-window scrape caching, compressed JPEG screenshots, and automatic per-model rate-limit/timeout cooldowns across **Google Gemini**, **OpenRouter**, **AI Pipe**, and **Groq**. If an attempt scores `< 1/1` (e.g., `0.5/1`), it automatically rotates to the next untried model family inside the same window while GA6 preserves your best score.
3. **Zero-API Emergency Survival Layer:** If every cloud API key hits `429` simultaneously, the agent falls back to local CPU **Tesseract OCR** and **SVG axis-scale geometry math** on the GitHub Actions runner and opens an emergency GitHub Issue alert.

---

## Important Grading Rules (Read Before Setup)

* **Use your own login session:** Never copy `GA6_STORAGE_STATE` or `GA6_URL` from a classmate. Your `assignment` ID in `report.json` must match the `@ds.study.iitm.ac.in` account you log in with.
* **Keep your output repo Public and clean:** `report.json`, `README.md`, and `extract.txt` must be committed at the **repository root** (not inside a subfolder). The agent handles this automatically.
* **Never put your exam email or tokens in your public output repo:** The script blocks accidental leaks via `FORBIDDEN_PATTERNS`. Only share your IITM email privately if you contact the course team for manual review.
* **Keep your watcher repo Private:** Never commit `storage_state.json`, API keys, or tokens to any repository.

---

## Setup Guide (5 Minutes, $0 Cost)

### Step 1: Create Your Repositories
1. Create a **Private** copy of this repository (for running the GitHub Actions watcher).
2. Create a separate **Public** repository (e.g., `your-username/ga6-chart-output`) initialized with a README. This is where the agent will push `report.json`, `README.md`, and `extract.txt`.

### Step 2: Export Your GA6 Login Session
Run `capture_login.py` locally once, sign into your IITM exam account on the GA6 page, and copy the base64 output as `GA6_STORAGE_STATE`.

### Step 3: Gather Free API Keys (Stack All 4 for Best Reliability)
You only need **at least one** LLM key, but adding all four free pools eliminates single-provider `429` lockouts:

| Secret Name | Required? | Where to Get It (Free, No Card) | Notes |
|---|---|---|---|
| `GA6_STORAGE_STATE` | **Required** | Output of `capture_login.py` | Base64-encoded Playwright session from **your own** IITM login |
| `GA6_URL` | **Required** | Your GA6 assignment page URL | Exact URL showing Question 2 |
| `PUBLIC_REPO` | **Required** | `your-username/your-public-repo` | Must be **Public**; format `owner/repo` (no `https://github.com/`) |
| `GH_PAT` | **Required** | GitHub Settings → Developer settings → Personal access tokens | Needs write access (`Contents: Read and write` or `repo`) to `PUBLIC_REPO` |
| `GEMINI_API_KEY` | Recommended | [Google AI Studio](https://aistudio.google.com/apikey) | Uses `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.8-flash`, `gemini-4-hydrogen` |
| `OPENROUTER_API_KEY` | Recommended | [OpenRouter Keys](https://openrouter.ai/settings/keys) | Free Vision fallback (`nvidia/nemotron-3.5-super-vl:free` + `openrouter/free`). **Set Credit Limit to Unlimited** and in **Account → Privacy**, enable **Allow free endpoints that train on request data** |
| `GROQ_API_KEY` | Recommended | [Groq Console](https://console.groq.com/keys) | Fast text/DOM JSON fallback (`gpt-oss-120b`, `qwen3.8-27b`, `gpt-oss-20b`) |
| `OPENAI_API_KEY` | Recommended | Your IITM **AI Pipe** token | Uses `gpt-6-luna` via `https://aipipe.org/openai/v1` |

> **Pro tip (Multi-Key Rotation):** Any LLM secret (`GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `OPENAI_API_KEY`) accepts **comma-separated keys** (e.g., `AIzaKey1,AIzaKey2` from two separate Google Cloud projects) to multiply your free quota automatically.

### Step 4: Add GitHub Actions Secrets
In your **Private** watcher repository:
1. Go to **Settings → Secrets and variables → Actions → New repository secret**.
2. Add the 4 required secrets plus all LLM keys you created above.
3. Go to **Settings → Actions → General → Workflow permissions** and confirm **Read and write permissions** is enabled (required for automatic 5-hour re-dispatch and Issue email alerts).

### Step 5: Launch & Verify
1. Open the **Actions** tab → **GA6 Chart Scheduler** → **Run workflow** → **Run workflow**.
2. Click the running job → **watch → Run chart watcher** and verify:
   * Your configured secrets appear as `***` in the `env:` block.
   * Startup logs show:
     ```text
     Configured LLM providers: ['gemini-3.5-flash-lite', 'openrouter/nemotron-3.5-super-vl:free', ...]
     Zero-API Survival Layers: canvas-hook=ON, script/csv/svg-parser=ON, offline-ocr=ON, svg-math=ON
     [HH:MM:SS] Closed. Sleeping 25s...
     ```
3. Leave it running. Every 5 hours it automatically chains a fresh run (exit code `42`).

---

## Notifications & Final Portal Check

* **Solved (`1/1`):** Stops immediately and opens a GitHub Issue titled `GA6 Solved: Best score 1/1 achieved` (GitHub emails you). Open GA6 once afterward to confirm `Best score: 1` and click the outer **Check** / assignment **Save** button if your portal requires saving the full assignment.
* **Partial score (e.g., `0.5/1`):** Does **not** stop; keeps your best score safe on GA6 and continues rotating models/windows to reach `1/1`.
* **Session expired / crash:** Opens a `GA6 Watcher Stopped` Issue. Re-run `capture_login.py`, update `GA6_STORAGE_STATE`, and click **Run workflow** again.
