# Project Specification: CalPERS Investment Memo Extractor

## 1. Overview

A Phoenix LiveView application — run locally on a workstation — that allows the user to upload CalPERS investment committee memos (PDFs), extracts structured information using Google Cloud Document AI, summarizes key data points using an agentic LLM workflow (Jido), and displays the results in a browser with human-in-the-loop verification before data is finalized.

---

## 2. Problem Statement

CalPERS investment memos follow a semi-structured format that varies across asset classes, time periods, and authors. Key information — fund names, commitment amounts, management fees, performance benchmarks, risk factors, and voting recommendations — is buried in dense PDF documents that are tedious to manually parse. This app automates extraction and summarization while maintaining analyst oversight through a verification workflow.

---

## 3. Goals

- Accept PDF uploads of CalPERS investment memos (single or batch).
- Extract text and structural elements (tables, headers, sections) via GCP Document AI.
- Use an agentic workflow (Jido) to interpret the flexible memo structure, identify key fields, and produce a structured summary.
- Present extracted data in a clear, reviewable web interface.
- Require human verification before extracted data is marked as "confirmed."
- Store confirmed extractions for search, comparison, and export.
- Provide multi-year portfolio views (commitment trends, fee comparisons, performance targets) built directly from confirmed data, with browser download of filtered results.

---

## 4. Architecture

### 4.1 High-Level Flow

```
Upload (PDF) ──► Document AI (OCR + Layout) ──► Jido Agent Pipeline ──► Structured Output
                                                      │
                                                      ├─ Section Classifier Agent
                                                      ├─ Field Extractor Agent
                                                      ├─ Summarizer Agent
                                                      └─ Confidence Scorer Agent
                                                              │
                                                              ▼
                                                   Verification Queue (LiveView)
                                                              │
                                                              ▼
                                                     Confirmed Data (SQLite)
                                                              │
                                              ┌───────────────┼───────────────┐
                                              ▼               ▼               ▼
                                       Portfolio Views   Search/Filter   CSV/JSON Export
                                     (charts, tables)                   (browser download)
```

### 4.2 Technology Stack

| Layer | Technology |
|---|---|
| Language | Elixir 1.17+ / OTP 27+ |
| Web framework | Phoenix 1.7+ with LiveView |
| Agentic workflow | Jido (jido + jido_ai) |
| LLM provider | Google Gemini (via Jido AI) or Anthropic Claude |
| Document processing | GCP Document AI (Layout Parser processor) |
| Database | SQLite3 via Ecto (ecto_sqlite3) |
| File storage | Local filesystem (`priv/uploads/`) |
| Background processing | Task.Supervisor (async within the application) |
| GCP auth | Application Default Credentials (`gcloud auth application-default login`) |
| CSS | Tailwind (ships with Phoenix) |

### 4.3 Key Elixir Packages

```elixir
# mix.exs
defp deps do
  [
    # Web
    {:phoenix, "~> 1.7"},
    {:phoenix_live_view, "~> 1.0"},
    {:phoenix_html, "~> 4.0"},

    # Database
    {:ecto_sql, "~> 3.10"},
    {:ecto_sqlite3, ">= 0.0.0"},

    # Agentic AI
    {:jido, "~> 1.0"},
    {:jido_ai, "~> 0.5"},

    # GCP
    {:goth, "~> 1.4"},            # Google auth via ADC
    {:req, "~> 0.5"},             # HTTP client for Document AI REST calls

    # Utilities
    {:jason, "~> 1.4"},
    {:nimble_csv, "~> 1.2"},      # CSV export
  ]
end
```

---

## 5. GCP Document AI Integration

### 5.1 Authentication

The app runs locally and authenticates to GCP via Application Default Credentials. No service account keys are needed.

```bash
gcloud auth application-default login
```

Goth picks up the credentials automatically from `~/.config/gcloud/application_default_credentials.json`. No additional auth configuration is required.

### 5.2 Document AI Processor

Use the **Layout Parser** processor (or a custom-trained processor if CalPERS memo structure warrants it). The Layout Parser returns:

- Full OCR text
- Paragraphs and blocks with bounding boxes
- Tables with row/column structure
- Detected headings and list items
- Page segmentation

### 5.3 Processing Flow

1. Upload PDF is saved to `priv/uploads/`.
2. An async task calls the Document AI `processDocument` REST endpoint (or `batchProcess` for large files).
3. The response `Document` proto is parsed into an intermediate Elixir struct: `%DocumentResult{pages, text, tables, entities}`.
4. This struct is passed to the Jido agent pipeline.

### 5.4 API Call Shape

```elixir
defmodule CalpersMemo.DocumentAI do
  @processor "projects/PROJECT/locations/us/processors/PROCESSOR_ID"

  def process(pdf_bytes) do
    token = Goth.fetch!(CalpersMemo.Goth) |> Map.get(:token)

    Req.post!(
      "https://us-documentai.googleapis.com/v1/#{@processor}:process",
      headers: [{"authorization", "Bearer #{token}"}],
      json: %{
        rawDocument: %{
          content: Base.encode64(pdf_bytes),
          mimeType: "application/pdf"
        }
      }
    )
    |> then(& &1.body)
    |> parse_document_response()
  end
end
```

---

## 6. Jido Agent Pipeline

The extraction uses a multi-agent pipeline via Jido. Each agent is a focused Action that operates on the Document AI output and progressively builds a structured extraction.

### 6.1 Agent Definitions

**SectionClassifier** — Identifies which sections are present in this particular memo (the structure varies). Outputs a section map.

```elixir
defmodule CalpersMemo.Agents.SectionClassifier do
  use Jido.Action,
    name: "section_classifier",
    description: "Classify document sections from Document AI layout output",
    schema: [
      document_text: [type: :string, required: true],
      layout_blocks: [type: {:list, :map}, required: true]
    ]

  # Uses LLM to map blocks → known section types
  # Returns: %{sections: [%{type: :fund_overview, start: 0, end: 45}, ...]}
end
```

Known section types (non-exhaustive, agent handles unknowns gracefully):
- Fund Overview / Investment Summary
- Investment Strategy & Terms
- Fee Structure (management fee, carry, hurdle)
- Historical Performance / Track Record
- Risk Factors
- Staff Recommendation / Voting Item
- ESG / Policy Compliance
- Appendices / Exhibits

**FieldExtractor** — Given classified sections, extracts specific fields into a normalized schema. Runs per-section with section-type-aware prompting.

Target fields include (but the agent is instructed to surface any additional notable fields):

| Field | Type | Example |
|---|---|---|
| fund_name | string | "Blackstone Real Estate Partners X" |
| manager | string | "Blackstone Group" |
| asset_class | enum | private_equity, real_estate, infrastructure, ... |
| commitment_amount | money | $800,000,000 |
| management_fee | string | "1.5% on committed capital during investment period" |
| carried_interest | string | "20% above 8% preferred return" |
| investment_period | string | "5 years" |
| fund_term | string | "10 years + two 1-year extensions" |
| target_return | string | "Net IRR 12-15%" |
| benchmark | string | "MSCI US REIT Index + 150bps" |
| staff_recommendation | string | "Approve $800M commitment" |
| vote_date | date | 2024-03-18 |
| risk_factors | list(string) | ["Concentration risk", "Leverage", ...] |

**Summarizer** — Produces a human-readable executive summary (3–5 paragraphs) from the extracted fields and original text.

**ConfidenceScorer** — Reviews each extracted field and assigns a confidence level (high / medium / low) based on extraction quality, ambiguity, and whether the source text clearly supports the value. Fields scored "low" are flagged for mandatory review.

### 6.2 Pipeline Execution via Jido

```elixir
defmodule CalpersMemo.Pipeline do
  def run(document_result) do
    {:ok, sections} =
      Jido.Workflow.Chain.run([
        {CalpersMemo.Agents.SectionClassifier, %{
          document_text: document_result.text,
          layout_blocks: document_result.blocks
        }},
        {CalpersMemo.Agents.FieldExtractor, %{}},
        {CalpersMemo.Agents.Summarizer, %{}},
        {CalpersMemo.Agents.ConfidenceScorer, %{}}
      ])

    sections
  end
end
```

### 6.3 Handling Flexible Memo Structure

CalPERS memos vary significantly. The system handles this by:

1. **Schema-flexible extraction**: The FieldExtractor agent is not hard-coded to expect all fields. It extracts what's present and marks missing fields as `:not_found` rather than hallucinating values.
2. **Section classification first**: Rather than assuming a fixed document layout, the SectionClassifier identifies what exists in this memo and where, allowing downstream agents to adapt.
3. **Catch-all "additional notes" field**: Any information the agent deems relevant but doesn't fit a known field gets captured in a freeform `additional_notes` list.
4. **Template hints (optional)**: The system can maintain a small library of known memo templates (by date range or asset class) to provide hints to the classifier, but never requires a match.

---

## 7. Verification Workflow

Verification is core to this system — extracted data is **never treated as ground truth** without human confirmation.

### 7.1 States

```
┌──────────┐     ┌────────────┐     ┌───────────┐
│ PENDING  │────►│ IN_REVIEW  │────►│ CONFIRMED │
└──────────┘     └─────┬──────┘     └───────────┘
                       │
                       ▼
                 ┌───────────┐
                 │ CORRECTED │──► (re-runs confidence scoring) ──► CONFIRMED
                 └───────────┘
```

- **Pending**: Extraction complete, awaiting review.
- **In Review**: A user has opened the verification view.
- **Corrected**: User edited one or more fields; the edit is stored as an override with an audit trail.
- **Confirmed**: User has approved all fields (original or corrected). Data is now queryable.

### 7.2 Verification UI

The LiveView verification page shows:

- The original PDF (rendered inline via `<iframe>` or pdf.js).
- A side-by-side panel of extracted fields, each with:
  - The extracted value (editable text input).
  - The confidence badge (high / medium / low).
  - A "source highlight" button that scrolls the PDF to the region the value was extracted from (using bounding box data from Document AI).
  - Accept / Edit toggle per field.
- A global "Confirm All" button (disabled until all low-confidence fields are individually reviewed).
- Diff view for any corrected fields showing original extraction vs. human override.

### 7.3 Audit Trail

Every field stores:

```elixir
%FieldExtraction{
  field_name: "commitment_amount",
  extracted_value: "$800,000,000",
  confirmed_value: "$800,000,000",  # same if accepted, different if corrected
  confidence: :high,
  source_page: 3,
  source_bbox: %{x: 120, y: 340, w: 200, h: 30},
  status: :confirmed,
  reviewed_at: ~U[2024-03-20 14:30:00Z]
}
```

---

## 8. Data Model

### 8.1 Core Schemas

```elixir
# Memo upload record
schema "memos" do
  field :filename, :string
  field :file_path, :string
  field :file_hash, :string             # SHA-256 for deduplication
  field :status, Ecto.Enum, values: [:uploading, :processing, :extracted, :verified, :failed]
  field :page_count, :integer
  field :error_message, :string

  has_one :extraction, Extraction
  timestamps()
end

# Extraction result
schema "extractions" do
  belongs_to :memo, Memo
  field :raw_document_ai, :map          # Full Document AI response (stored as JSON text in SQLite)
  field :sections, {:array, :map}       # Classified sections
  field :summary, :string               # Generated executive summary
  field :status, Ecto.Enum, values: [:pending, :in_review, :confirmed]

  has_many :field_extractions, FieldExtraction
  timestamps()
end

# Individual extracted fields
schema "field_extractions" do
  belongs_to :extraction, Extraction
  field :field_name, :string
  field :extracted_value, :string
  field :confirmed_value, :string
  field :confidence, Ecto.Enum, values: [:high, :medium, :low]
  field :source_page, :integer
  field :source_bbox, :map
  field :status, Ecto.Enum, values: [:pending, :accepted, :corrected]
  field :reviewed_at, :utc_datetime

  timestamps()
end
```

### 8.2 Indexes

- `memos.file_hash` (unique) — prevent duplicate uploads.
- `extractions.status` — query pending reviews.
- `field_extractions.confidence` — filter low-confidence items.

### 8.3 SQLite Considerations

- **WAL mode**: Enable Write-Ahead Logging in the Repo config (`journal_mode: :wal`) for best read/write performance.
- **JSON fields**: Ecto maps are stored as JSON text columns. Use SQLite's `json_extract()` in raw queries if you need to filter on nested values.
- **No `ecto.create` needed**: SQLite auto-creates the database file on first migration.
- **Backups**: The entire database is a single file — just copy it (`cp calpers_memo.db backup.db`).

### 8.4 Portfolio Query Layer

The portfolio views (Section 9.4) are backed by a `CalpersMemo.Portfolio` context module that queries confirmed extractions and pivots them into analysis-friendly structures. The key design constraint: field extractions are stored as rows (one per field per memo), so portfolio queries must pivot them into columnar shapes for display.

```elixir
defmodule CalpersMemo.Portfolio do
  @doc """
  Returns confirmed commitments as a list of maps, one per memo,
  with extracted fields pivoted into columns. Accepts filter params
  for year range, asset class, and manager.
  """
  def list_commitments(filters \\ %{}) do
    # Joins memos → extractions → field_extractions
    # WHERE extractions.status = :confirmed
    # Pivots field_extractions rows into a single map per memo:
    #   %{fund_name: "...", commitment_amount: "...", vote_date: ~D[...], ...}
    # Applies filters on pivoted values
  end

  @doc """
  Aggregates commitment totals by year and asset class
  for the portfolio overview charts.
  """
  def commitments_by_year(filters \\ %{}) do
    # Returns: [%{year: 2021, asset_class: "private_equity", total: 2_400_000_000}, ...]
  end

  @doc """
  Returns fee structures for comparison, parsed where possible
  from free-text into numeric values.
  """
  def fee_comparison(filters \\ %{}) do
    # Returns raw text plus best-effort parsed numeric values
    # %{fund_name: "...", mgmt_fee_text: "1.5% on committed", mgmt_fee_pct: 1.5, ...}
  end
end
```

The pivot from row-per-field to column-per-memo happens in Elixir (not SQL) to keep the queries simple and avoid SQLite-specific pivot syntax. Since the dataset is small (hundreds to low thousands of memos at most), this is efficient enough to do in-memory.

---

## 9. Web Interface (Phoenix LiveView)

### 9.1 Routes

| Route | View | Purpose |
|---|---|---|
| `/` | Dashboard | Overview: recent uploads, pending reviews, stats |
| `/upload` | Upload | Drag-and-drop PDF upload (single or batch) |
| `/memos` | Memo List | Filterable table of all memos with status |
| `/memos/:id` | Memo Detail | View extraction results + original PDF |
| `/memos/:id/verify` | Verification | Side-by-side review and confirmation UI |
| `/portfolio` | Portfolio Overview | Multi-year view of all confirmed commitments |
| `/portfolio/commitments` | Commitments Table | Sortable, filterable table of all commitments across years |
| `/portfolio/fees` | Fee Analysis | Fee structure comparison across funds and vintages |
| `/portfolio/performance` | Performance | Target returns and benchmarks over time |
| `/search` | Search | Full-text search across confirmed extractions |
| `/export` | Export | CSV/JSON browser download of confirmed data |

### 9.2 Upload Flow (LiveView)

1. User drops PDF(s) onto the upload zone (Phoenix LiveView uploads).
2. File hash is computed; duplicates are flagged immediately.
3. Upload is saved and an async processing task is spawned via `Task.Supervisor`.
4. The UI shows real-time progress via PubSub:
   - "Uploading..." → "Processing with Document AI..." → "Running extraction agents..." → "Ready for review"
5. User is linked to the verification page when processing completes.

### 9.3 Dashboard

The dashboard shows:
- Count of memos by status (processing / pending review / confirmed).
- Recent uploads with quick-action links.
- Aggregate stats from confirmed extractions (total commitment amounts by asset class, fee distributions, etc.).

### 9.4 Portfolio Data Views (Multi-Year)

Once memos are confirmed, their extracted data feeds a set of portfolio-level views that span multiple years. These views query only confirmed extractions and are the primary way to use the accumulated data. All portfolio views share a common filter bar: year range, asset class, and manager.

**Portfolio Overview** (`/portfolio`)

The top-level portfolio page provides a year-over-year summary of CalPERS investment activity built from confirmed memo data. It displays:

- **Annual commitment totals**: A bar or line chart showing total dollar commitments per year, broken down by asset class (private equity, real estate, infrastructure, etc.). Built with a LiveView charting library (e.g., `VegaLite` via `livebook` chart components, or a simple JS chart hooked into LiveView).
- **Asset class allocation over time**: A stacked area or stacked bar chart showing how the mix of commitments shifts across years.
- **Active managers**: A count of distinct managers per year, with a link to drill down.
- **Year selector**: Click any year to filter the sub-views below.

This page is the default landing page for analysis work (distinct from the `/` dashboard, which is oriented around upload/review workflow status).

**Commitments Table** (`/portfolio/commitments`)

A sortable, filterable table of every confirmed commitment across all processed memos. Columns include: fund name, manager, asset class, commitment amount, vote date, fund term, and a link to the source memo. Key behaviors:

- **Sort** by any column (click header to toggle asc/desc).
- **Filter** by year range, asset class, manager, and minimum/maximum commitment size.
- **Group-by toggle**: Group rows by year, by asset class, or by manager, with subtotals.
- **Inline sparklines** (optional): Small visual indicators next to managers showing how many funds CalPERS has committed to with that manager over time.

This table is the workhorse view for comparing commitments side by side and is backed by a straightforward Ecto query against the `field_extractions` table joined through `extractions` and `memos`.

**Fee Analysis** (`/portfolio/fees`)

A focused view for comparing fee structures across funds and vintages:

- **Fee comparison table**: Fund name, management fee, carried interest, hurdle rate, fund term — one row per fund, sortable by any column.
- **Fee trend indicators**: Highlight where fee terms have moved over time for repeat managers (e.g., "Blackstone fund IX charged 1.5% mgmt fee; fund X charges 1.25%").
- **Outlier flagging**: Visually flag funds whose fee terms fall outside the interquartile range for their asset class and vintage year.

Since fee terms are stored as free-text strings (see Section 6.1, FieldExtractor), this view parses them for display where possible (e.g., extracting the numeric percentage from "1.5% on committed capital") but always shows the original extracted text as a tooltip for transparency.

**Performance** (`/portfolio/performance`)

Displays target returns and benchmarks as stated in the memos:

- **Target return comparison**: A table of fund name, stated target net IRR, and benchmark, sortable and filterable.
- **Benchmark distribution**: A simple histogram or dot plot showing the spread of target returns by asset class.

Note: this view shows *prospective* targets from the memos, not actual realized performance. The data is only as current as the memos that have been uploaded and confirmed.

### 9.5 Export

The `/export` page provides browser downloads of confirmed data. Available formats:

- **CSV**: Flat export of all confirmed fields, one row per memo. Suitable for import into Excel or Google Sheets. Generated server-side via `NimbleCSV` and sent as a `content-disposition: attachment` response.
- **JSON**: Structured export preserving nested data (e.g., risk factors as arrays). Same download mechanism.

Both formats respect the current filter state — if the user has filtered to a specific year range or asset class in the portfolio views, the export link carries those filters through so the download matches what's on screen.

```elixir
defmodule CalpersMemoWeb.ExportController do
  use CalpersMemoWeb, :controller

  def csv(conn, params) do
    data = CalpersMemo.Portfolio.list_confirmed_extractions(params)

    conn
    |> put_resp_content_type("text/csv")
    |> put_resp_header("content-disposition", "attachment; filename=\"calpers_extractions.csv\"")
    |> send_resp(200, CalpersMemo.Export.to_csv(data))
  end
end
```

---

## 10. Async Processing

### 10.1 Task.Supervisor

The initial implementation uses `Task.Supervisor` for background processing. A named supervisor is started in the application's supervision tree and used to spawn async extraction tasks after upload.

```elixir
# In application.ex supervision tree
children = [
  {Task.Supervisor, name: CalpersMemo.TaskSupervisor},
  # ...
]
```

### 10.2 Processing Task

```elixir
defmodule CalpersMemo.ProcessMemo do
  def run_async(memo_id) do
    Task.Supervisor.start_child(CalpersMemo.TaskSupervisor, fn ->
      process(memo_id)
    end)
  end

  defp process(memo_id) do
    memo = Memos.get_memo!(memo_id)

    with {:ok, pdf_bytes} <- File.read(memo.file_path),
         {:ok, doc_result} <- CalpersMemo.DocumentAI.process(pdf_bytes),
         {:ok, extraction} <- CalpersMemo.Pipeline.run(doc_result),
         {:ok, _} <- Memos.save_extraction(memo, extraction) do
      Memos.update_status(memo, :extracted)
      Phoenix.PubSub.broadcast(CalpersMemo.PubSub, "memo:#{memo_id}", {:status, :extracted})
    else
      {:error, reason} ->
        Memos.update_status(memo, :failed, reason)
    end
  end
end
```

This is intentionally simple. Tasks are fire-and-forget with no automatic retries or persistence across restarts. See Section 13 for the planned upgrade path to Oban.

---

## 11. Configuration

### 11.1 Configuration

Most values are hardcoded in `config/config.exs` since this runs locally. The only things that vary per-machine are GCP project details and LLM choice.

| Variable | Required | Description |
|---|---|---|
| `GCP_PROJECT_ID` | Yes | Google Cloud project |
| `DOCUMENT_AI_PROCESSOR_ID` | Yes | Document AI processor resource name |
| `GCP_LOCATION` | No | Document AI region (default: `us`) |
| `LLM_PROVIDER` | No | `gemini` or `anthropic` (default: `gemini`) |
| `ANTHROPIC_API_KEY` | If using Claude | API key for Claude |

These can be set in a `.env` file and loaded via `source .env` before running `mix phx.server`, or placed directly in `config/dev.exs`.

Hardcoded defaults (no env var needed):
- **Database path**: `calpers_memo_dev.db` (in the project root)
- **Upload directory**: `priv/uploads/`
- **Phoenix host**: `localhost`
- **Phoenix port**: `4000`

### 11.2 Setup

```bash
# Prerequisites: Elixir 1.17+, gcloud CLI installed

# Authenticate to GCP
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
gcloud services enable documentai.googleapis.com

# App setup
mix deps.get
mix ecto.migrate
mix phx.server

# Open http://localhost:4000
```

---

## 12. Testing Strategy

| Layer | Approach |
|---|---|
| Document AI parsing | Fixture-based tests with saved API responses (avoid hitting the API in CI) |
| Jido agents | Unit test each agent with known input/output pairs from real memo samples |
| Verification workflow | LiveView test cases covering accept, correct, and confirm flows |
| Portfolio queries | Seed the database with a known set of confirmed extractions spanning multiple years; assert that aggregation, filtering, grouping, and pivot logic produce expected results |
| Portfolio views | LiveView tests for filter interactions, sort toggling, and chart data binding |
| Export | Verify CSV and JSON output matches the current filter state and contains all expected columns |
| End-to-end | A small set of real CalPERS memos (publicly available from board meeting archives) processed through the full pipeline with verified expected outputs |
| Confidence scoring | Regression tests: ensure known-ambiguous fields score low and known-clear fields score high |

---

## 13. Future Enhancements

- **Oban for job processing**: Replace `Task.Supervisor` with Oban (+ `oban_sqlite3`) for persistent, retryable background jobs. This adds automatic retries with backoff, job persistence across application restarts, concurrency controls per queue (e.g., limit Document AI calls to 2 at a time), scheduled/recurring jobs, and observability via Oban Web. This is the most obvious next step once the core extraction pipeline is stable.
- **Custom Document AI processor**: Train a CalPERS-specific processor using labeled memo samples for higher-accuracy entity extraction.
- **Realized performance tracking**: Extend the performance view to incorporate actual realized returns (from separate data sources) alongside the prospective targets extracted from memos.
- **RAG for context**: Index confirmed memo data for retrieval-augmented Q&A ("What was CalPERS' largest PE commitment in 2023?").
- **Cloud deployment**: If the tool needs to be shared with a team, add user auth (`phx_gen_auth` or GCP IAP), migrate to Postgres, swap local file storage for a GCS bucket, and deploy to Cloud Run or Fly.io.

---

## 14. Open Questions

1. **LLM choice for Jido agents**: Gemini (native GCP integration, no extra API key) vs. Claude (stronger at nuanced document interpretation). Consider supporting both and comparing quality.
2. **Document AI processor type**: Start with the general Layout Parser. If extraction quality is insufficient, invest in training a custom processor with labeled CalPERS memo samples.
3. **PDF rendering in verification UI**: Use pdf.js for in-browser rendering with bounding box overlays, or a simpler iframe embed?
