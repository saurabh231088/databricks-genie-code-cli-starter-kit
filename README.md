# databricks-genie-code-cli-starter-kit

*Updated November 28, 2026, for Databricks Genie Code CLI 0.5.1 (GA).*

A production-ready starter kit repository for **Databricks Genie Code CLI (GA, v0.5.1)** containing reusable templates (`AGENTS.md`, `genie_cli_billing.sql`, `setup_genie_mcp.sh`, and `revenue_metrics.sql`) alongside a complete 22-question engineering reference covering repository layout, skills layering, MCP refresh, DABs validation, and FinOps SQL.

## 1. What is Databricks Genie Code CLI (GA) and when should I use it?

**Short answer:** Databricks Genie Code CLI (Generally Available since November 18, 2026; currently v0.5.1) is a terminal-native AI engineering agent that edits local repositories, queries Unity Catalog metadata, and validates Databricks Asset Bundles under your personal OAuth identity. Use it for Git-backed pipelines and multi-file refactors.

- Runs locally on macOS, Linux, and Windows 11 with direct filesystem, Git, and terminal tool access.
- Best suited for Databricks Asset Bundles (DABs), Lakeflow pipelines, local pytest suites, and multi-file SQL or PySpark refactors.
- Executes strictly under your personal Unity Catalog permissions via interactive OAuth U2M authentication.

```bash
cd my-lakehouse-repo
genie --version
genie
```

## 2. How do I install, verify, and update Genie Code CLI (v0.5.1) on macOS, Linux, and Windows?

**Short answer:** Ensure Databricks CLI v1.0.0 or newer is installed first, then run the official install script for macOS/Linux (curl) or Windows 11 (PowerShell irm). Confirm binary health with genie --version and genie doctor --summary, and re-run the installer anytime to upgrade to v0.5.1+.

- macOS and Linux install directly from the official GitHub releases download endpoint.
- Windows 11 installs natively via PowerShell or inside WSL2 for POSIX shell compatibility.
- Re-running the official installer cleanly updates your local binary to the latest GA patch (v0.5.1).

```bash
# macOS / Linux install or update
curl -fsSL https://github.com/databricks/genie-code-cli/releases/latest/download/install.sh | bash

# Windows 11 PowerShell install
# irm https://github.com/databricks/genie-code-cli/releases/latest/download/install.ps1 | iex

genie --version
genie doctor --summary
```

## 3. What are the workspace, Unity Catalog, and Databricks CLI prerequisites for Genie Code CLI?

**Short answer:** You need Databricks CLI v1.0.0 or higher, a Unity Catalog-enabled workspace with Genie Code enabled by workspace admins, an active OAuth U2M CLI profile, and standard Unity Catalog grants on the catalogs, schemas, and SQL warehouses you intend to query.

- Databricks CLI v1.0.0+ is required for modern OAuth U2M profile handling and token exchange.
- Workspace admins must enable Genie Code and ensure the workspace sits in a supported pay-as-you-go region.
- Users only see tables, volumes, and metric views permitted by their existing Unity Catalog grants.

```bash
databricks --version
databricks auth profiles
databricks auth login --host https://<your-workspace>.cloud.databricks.com
```

## 4. How does authentication work in Genie Code CLI (OAuth U2M vs PAT vs M2M)?

**Short answer:** Genie Code CLI uses interactive OAuth user-to-machine (U2M) authentication via your active Databricks CLI profile so every query runs strictly under your personal Unity Catalog identity. Static PATs and unattended OAuth M2M service principals are not used for interactive genie sessions.

- OAuth U2M issues short-lived, automatically refreshed tokens bound to your SSO identity—eliminating static token leakage.
- Workspace admins retain full user-level attribution across Unity Catalog audit logs and Unity Gateway telemetry.
- For unattended CI/CD automation requiring service principals or PATs, use Unity Gateway CLI wrappers such as ug codex --use-pat.

```bash
# Bind a named profile via OAuth U2M
databricks auth login --host https://<your-workspace>.cloud.databricks.com --profile prod
databricks auth token --profile prod | jq -r .expiry
```

## 5. How do I use Genie Code CLI for local Python, Polars, and DuckDB data analysis without opening the UI?

**Short answer:** Authenticate with databricks auth login, inspect Unity Catalog schemas via databricks genie ask, and run fast local Polars or DuckDB profiling scripts against Parquet or CSV extracts directly in your terminal—iterating in milliseconds before promoting validated logic to PySpark or Lakeflow.

- Eliminates cluster warm-up delays during exploratory profiling and edge-case schema debugging.
- Use databricks genie ask to verify remote Unity Catalog column names and business definitions without opening a browser.
- Ask genie to translate validated local Polars/DuckDB logic directly into production PySpark or Databricks SQL.

```bash
databricks genie ask "List columns and partition keys for main.sales.orders_gold"

python3 -c "
import polars as pl
df = pl.read_parquet('./data/orders_sample.parquet')
print(df.group_by('region').agg(pl.len().alias('rows'), pl.col('net_amount').sum().alias('revenue')))
"
```

## 6. How do I keep long-running Genie Code CLI tasks resumable using tmux and checkpoints?

**Short answer:** Launch genie inside a named tmux session so laptop sleep, VPN drops, or terminal crashes never terminate multi-step migrations. When reconnecting, reattach with tmux attach and restore full conversation checkpoints cleanly using genie resume --last or /resume.

- Named tmux sessions decouple your agent lifecycle from your terminal window or Wi-Fi connection.
- genie resume --last rehydrates prior conversation context and tool state immediately on startup.
- Inside an active session, /resume lets you select from recent saved checkpoints.

```bash
# Start a persistent named tmux session
tmux new -s genie-etl
genie

# After disconnect or laptop sleep, reattach and resume:
tmux attach -t genie-etl
genie resume --last
```

## 7. How do I configure custom instructions and coding standards with AGENTS.md?

**Short answer:** Commit a concise AGENTS.md file at the root of your Git repository defining Unity Catalog three-level namespace rules, OAuth-only security policies, certified Metric View conventions, and mandatory pytest or DABs validation commands so every teammate’s Genie Code CLI session applies identical standards.

- Genie Code CLI automatically reads root AGENTS.md at session startup—no manual copy-pasting required.
- Keep AGENTS.md under ~40 high-signal bullet rules to avoid unnecessary per-turn context token bloat.
- Version-control AGENTS.md alongside your SQL and PySpark so coding standards evolve through normal pull requests.

```markdown
# AGENTS.md — Databricks Repository Standards (v0.5.1)
- Always qualify tables with three-level Unity Catalog namespaces (catalog.schema.table).
- Never hardcode PATs or secrets; rely strictly on active Databricks CLI OAuth profiles.
- Prefer certified Unity Catalog Metric Views (MEASURE()) over ad hoc KPI formulas.
- Run pytest tests/unit/ and databricks bundle validate -t dev before proposing deploys.
```

## 8. How do skills work in Genie Code CLI (~/.genie/skills/.system/, ~/.genie/skills/, .agents/skills/) vs workspace .assistant/skills/?

**Short answer:** Genie Code CLI layers three local skill directories: ~41 bundled system skills in ~/.genie/skills/.system/, personal user skills in ~/.genie/skills/, and Git-committed team skills in .agents/skills/. Workspace Genie Code uses a separate Workspace/.assistant/skills/ directory inside Databricks.

- ~/.genie/skills/.system/: Built-in Databricks system skills (~41 bundled Lakehouse, DABs, and SQL skills).
- ~/.genie/skills/<name>/SKILL.md: Personal CLI shortcuts stored locally on your machine.
- .agents/skills/<name>/SKILL.md: Shared team skills committed to Git so every engineer gets them after git pull.
- Workspace/.assistant/skills/: Separate skill directory loaded by workspace UI Genie Code.

```text
~/.genie/skills/
  ├── .system/                    # ~41 bundled Databricks skills
  └── write-query/SKILL.md        # Personal CLI skill

my-databricks-repo/
  ├── AGENTS.md                   # Repo guardrails (Git-tracked)
  └── .agents/skills/
      └── dabs-deploy/SKILL.md    # Shared team skill (Git-tracked)
```

## 9. How do I convert an Anthropic or Claude Code skill (SKILL.md) to work in Genie Code CLI?

**Short answer:** Ensure the file is named SKILL.md with valid YAML frontmatter containing name and description, adapt tool steps to Unity Catalog namespaces, MEASURE() queries, and Databricks CLI commands, then save it to ~/.genie/skills/<name>/SKILL.md for CLI or .agents/skills/<name>/SKILL.md for teams.

- YAML frontmatter (name and description) tells Genie Code CLI exactly when to invoke the skill automatically.
- Replace generic SQL assumptions with three-level Unity Catalog names and EXPLAIN validation checks.
- Mirror the same SKILL.md into Workspace/.assistant/skills/<name>/SKILL.md if you also want identical behavior in workspace UI.

```yaml
---
name: write-query
description: Generate governed Databricks SQL queries using Unity Catalog namespaces and certified Metric Views.
---
# Instructions
1. Inspect Unity Catalog table schemas and column comments before drafting SQL.
2. Prefer MEASURE() queries against certified Metric Views for business KPIs.
3. Always qualify tables as catalog.schema.table with explicit partition filters.
4. Validate syntax with EXPLAIN before returning the final query.
```

## 10. How do I connect Databricks managed MCP servers (like Genie One MCP) and fix 401 token expiration errors?

**Short answer:** Configure managed Databricks MCP servers in your CLI profile under your active OAuth identity, and prevent mid-session HTTP 401 token expiration errors during long refactors by refreshing DATABRICKS_MCP_TOKEN via databricks auth token right before launching genie.

- Managed Databricks MCP servers (including Genie One MCP) expose governed workspace capabilities directly to your terminal agent.
- Short-lived OAuth access tokens can expire during multi-hour sessions, triggering 401 errors on MCP tool calls.
- Wrapping genie in a tiny shell helper guarantees every session starts with a fresh DATABRICKS_MCP_TOKEN.

```bash
genie_fresh() {
  local profile="${1:-DEFAULT}"
  export DATABRICKS_MCP_TOKEN="$(databricks auth token --profile "$profile" | jq -r .access_token)"
  echo "[ok] Refreshed DATABRICKS_MCP_TOKEN for profile: $profile"
  genie
}

genie_fresh prod
```

## 11. What is the relationship between Genie Code CLI, Unity Gateway CLI (ug), Agent Bricks CLI, and Databricks CLI?

**Short answer:** Databricks CLI is the foundational platform tool for auth, jobs, and DABs; Genie Code CLI (genie) is the interactive terminal coding agent; Unity Gateway CLI (ug) routes and audits external harnesses like Claude Code or Codex; and Agent Bricks CLI scaffolds production AI agent systems.

- databricks: Core workspace CLI (>= 1.0.0) handling OAuth login, DABs deployment, and API automation.
- genie: First-party terminal coding agent routing model traffic via /ai-gateway/clients/genie-cli/.
- ug: Unity Gateway CLI governing external agents (ug claude, ug codex, ug copilot, ug mcp add, ug usage).
- Agent Bricks CLI: Specialized CLI for building, evaluating, and deploying declarative production AI agents on Databricks.

```bash
databricks --version
genie --version
ug usage --days 30
```

## 12. How is Genie Code CLI billed, how do unified Genie budgets work, and how do I query DBU spend in system.billing.usage?

**Short answer:** Genie Code CLI shares one unified Genie Code budget with workspace UI, includes 150 free DBUs/month plus a 25% promotional discount through January 31, 2027, and can be audited in SQL by joining system.billing.usage with system.billing.list_prices filtered on billing_origin_product = 'GENIE'.

- Workspace admins configure a single unified Genie Code budget governing both CLI and workspace UI usage.
- Filter usage_metadata.genie.surface = 'GENIE_CODE_CLI' to isolate CLI consumption or group by surface to compare UI vs. CLI.
- Joining system.billing.list_prices on SKU, cloud, and effective price timestamps yields exact estimated USD spend.

```sql
SELECT
  u.usage_date,
  u.usage_metadata.genie.surface AS surface,
  ROUND(SUM(u.usage_quantity), 4) AS total_dbus,
  ROUND(SUM(u.usage_quantity * lp.pricing.default), 2) AS estimated_usd
FROM system.billing.usage u
JOIN system.billing.list_prices lp
  ON u.sku_name = lp.sku_name
  AND u.cloud = lp.cloud
  AND u.usage_end_time >= lp.price_start_time
  AND (lp.price_end_time IS NULL OR u.usage_end_time < lp.price_end_time)
WHERE u.billing_origin_product = 'GENIE'
  AND u.usage_metadata.genie.surface = 'GENIE_CODE_CLI'
  AND u.usage_date >= CURRENT_DATE() - INTERVAL 30 DAYS
GROUP BY ALL
ORDER BY u.usage_date DESC;
```

## 13. How do I find wasted tokens and optimize prompt costs with Unity Gateway Insights (Beta)?

**Short answer:** Use Unity Gateway Insights (Beta, launched November 17, 2026) to flag repetitive error-retry loops and oversized context turns across teams, run /compact between subtasks to shrink prompt history, use /side for quick lookups, and keep repository-root AGENTS.md concise.

- Unity Gateway Insights highlights sessions burning excessive tokens on failing test loops or giant file reads.
- Running /compact after finishing a subtask trims conversation history while retaining essential architectural decisions.
- Using /side for one-off syntax checks keeps your primary refactor thread clean and inexpensive.

```bash
# Check 30-day gateway consumption across governed coding harnesses
ug usage --days 30
```

## 14. Can I run Genie Code CLI in CI/CD pipelines with a Service Principal, or what is the supported alternative?

**Short answer:** Genie Code CLI requires interactive OAuth U2M authentication under a human developer identity and is not designed for unattended service principal CI/CD execution. The supported automation alternative is routing headless checks through Unity Gateway using ug claude or ug codex --use-pat with service principal credentials.

- Interactive OAuth U2M keeps human accountability intact for local terminal development.
- In GitHub Actions or Azure DevOps, authenticate a Databricks service principal and invoke ug codex --use-pat for automated SQL/DABs reviews.
- For developer-triggered local pre-commit hooks where OAuth U2M is already active, use genie exec --output-schema.

```bash
# Unattended CI/CD pattern via Unity Gateway + Service Principal token
export DATABRICKS_HOST="https://<your-workspace>.cloud.databricks.com"
export DATABRICKS_TOKEN="${DATABRICKS_SP_TOKEN}"
ug codex --use-pat "Audit ./sql/migrations/ for missing 3-level Unity Catalog namespaces"
```

## 15. How do I use Genie Code CLI in headless or structured JSON mode (genie exec --output-schema)?

**Short answer:** Invoke genie exec --output-schema with a JSON Schema file and redirect stdin from /dev/null so Genie Code CLI runs non-interactively and outputs strict, schema-validated JSON suitable for automated data quality audits, local pre-commit gates, and jq pipelines.

- Redirecting < /dev/null prevents the CLI from waiting on interactive terminal input.
- Enforcing a JSON Schema guarantees deterministic keys and types for downstream Python or bash assertions.
- Ideal for automated Parquet profiling, SQL namespace linting, and release-readiness checklists.

```bash
genie exec --output-schema ./schemas/dq_check.json \
  "Audit ./data/orders.parquet for null customer_id and duplicate order_id" < /dev/null | jq .
```

## 16. How do I validate proposed code changes safely before production (Ask-first mode, genie review, DABs validation)?

**Short answer:** Enforce a four-gate release workflow: keep Ask-first confirmation mode enabled so shell commands never auto-execute, inspect staged patches with /diff and genie review, run pytest plus databricks bundle validate -t dev, and verify silver-to-gold reconciliation SQL before merging.

- Gate 1 (Ask-first): Requires explicit human approval before disk writes or shell execution.
- Gate 2 (genie review): Catches missing three-level namespaces, unfiltered full-table scans, and schema drift.
- Gate 3 (pytest + databricks bundle validate -t dev): Verifies unit logic and DABs manifest integrity deterministically.
- Gate 4 (Reconciliation SQL): Confirms row counts and financial totals match between silver and gold layers.

```bash
genie review
pytest tests/unit/
databricks bundle validate -t dev
```

## 17. How do I debug failing Lakeflow / Delta Live Tables pipelines and inspect Unity Catalog lineage impact from the CLI?

**Short answer:** Export recent pipeline failure events via the Databricks CLI, prompt Genie Code CLI to correlate the stack trace with your local Lakeflow definitions and Unity Catalog downstream lineage, audit the fix with /diff, and re-validate using databricks bundle validate -t dev.

- Pulling JSON pipeline events locally lets Genie Code CLI inspect exact expectation violations alongside source code.
- Querying Unity Catalog lineage before modifying a silver column prevents silent breakage in downstream gold tables and dashboards.
- Always verify the repaired Lakeflow manifest against a dev target before deploying to production.

```bash
databricks pipelines list-pipeline-events <pipeline-id> --max-results 20 > /tmp/lakeflow_err.json
genie
# Prompt: "Read /tmp/lakeflow_err.json, locate the failing expectation in ./src/pipelines/, check downstream lineage, and show /diff"
```

## 18. How do I import BI dashboards and validate Unity Catalog Metric Views (YAML v1.1) using /importBI?

**Short answer:** Use /importBI in Genie Code with the November 26, 2026 Public Preview Power BI and Tableau Cloud connectors to convert joins, dimensions, and measures into Unity Catalog Metric Views (YAML v1.1) while validating outputs directly against the live BI source.

- Live connectors let /importBI check generated metric view results directly against Power BI and Tableau Cloud reports.
- Carefully inspect multi-fact visuals and grain boundaries (for example, order-header vs. line-item aggregations) before certifying.
- Query certified metric views consistently across SQL, dashboards, and Genie using MEASURE().

```sql
CREATE OR REPLACE VIEW main.sales.revenue_metrics
WITH METRICS LANGUAGE YAML AS $$
  version: 1.1
  source: main.sales.orders_gold
  filter: status IN ('confirmed', 'completed') AND is_intercompany = false
  dimensions:
    - name: Order Date
      expr: order_date
    - name: Region
      expr: region
  measures:
    - name: Net Revenue
      expr: SUM(gross_amount - discount_amount - return_amount)
      synonyms: ["net sales", "recognized revenue"]
$$;
```

## 19. How do I troubleshoot connection, auth, or profile issues using genie doctor --summary?

**Short answer:** Run genie doctor --summary as your first diagnostic step whenever authentication, workspace routing, or MCP calls fail. It inspects your Databricks CLI version (>= 1.0.0), active OAuth U2M token validity, AI Gateway reachability, and configured MCP servers in one concise output.

- Catches outdated Databricks CLI binaries (< 1.0.0) that break modern OAuth U2M token exchange.
- Flags expired OAuth tokens or mismatched host URLs inside ~/.databrickscfg immediately.
- Confirms whether local AGENTS.md, skills directories, and MCP servers loaded cleanly.

```bash
genie doctor --summary
# If OAuth token is stale, re-authenticate:
databricks auth login --host https://<your-workspace>.cloud.databricks.com
```

## 20. How do I switch between multiple Databricks workspaces and CLI profiles in one Genie Code CLI session?

**Short answer:** Define named profiles (such as dev, stage, and prod) in ~/.databrickscfg via databricks auth login --profile, then launch genie with DATABRICKS_CONFIG_PROFILE or switch target profiles between sessions—always running genie doctor --summary to confirm you are bound to the intended workspace.

- Explicitly setting DATABRICKS_CONFIG_PROFILE prevents accidental queries against production catalogs while developing.
- Pair named profiles with your MCP token refresh wrapper (genie_fresh dev vs. genie_fresh prod).
- Combine profile isolation with separate DABs targets (databricks bundle validate -t dev).

```bash
# Authenticate separate dev and prod profiles
databricks auth login --host https://<dev-ws>.cloud.databricks.com --profile dev
databricks auth login --host https://<prod-ws>.cloud.databricks.com --profile prod

# Launch Genie Code CLI bound explicitly to dev
DATABRICKS_CONFIG_PROFILE=dev genie doctor --summary
DATABRICKS_CONFIG_PROFILE=dev genie
```

## 21. How do I structure a production repository (DABs + AGENTS.md + .agents/skills/ + schemas/) for team-wide Genie Code CLI adoption?

**Short answer:** Place AGENTS.md and databricks.yml at the repository root, commit shared team skills under .agents/skills/, store headless JSON Schemas in schemas/, keep SQL/PySpark source under src/, and maintain fast local pytest suites in tests/ so every developer shares an identical governed workflow.

- Root AGENTS.md and .agents/skills/ ensure consistent AI behavior across every engineer’s laptop after git pull.
- Dedicated schemas/ directory standardizes genie exec --output-schema contracts for pre-commit data quality checks.
- Pairing src/ with databricks.yml enables deterministic databricks bundle validate -t dev on every pull request.

```text
lakehouse-revenue-repo/
├── AGENTS.md                         # Team coding & UC standards
├── databricks.yml                    # Databricks Asset Bundle config
├── .agents/skills/
│   └── write-query/SKILL.md          # Shared team skill
├── schemas/
│   └── dq_check.json                 # Structured JSON output schema
├── scripts/
│   └── setup_genie_mcp.sh            # Token refresh + tmux launcher
├── src/
│   ├── pipelines/                    # Lakeflow / SQL / PySpark
│   └── metrics/revenue_metrics.sql   # Unity Catalog Metric Views
└── tests/unit/                       # Local Polars/pytest checks
```

## 22. How do I build and deploy a Databricks App prototype end-to-end from Genie Code CLI?

**Short answer:** Scaffold a Python Streamlit, Dash, or FastAPI Databricks App locally with Genie Code CLI using app.yaml and requirements.txt, validate local UI behavior and SQL warehouse queries, then deploy directly to your workspace using databricks apps deploy or a Databricks Asset Bundle target.

- Genie Code CLI generates app.yaml, parameterized Unity Catalog SQL queries, and local unit tests in minutes.
- Use /plan to structure backend query modules separately from frontend UI components before generating files.
- Deploy deterministically via Databricks Asset Bundles so app permissions and SQL warehouse bindings stay version-controlled.

```bash
# Validate and deploy a Databricks App defined in your DABs repo
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks apps list
```
