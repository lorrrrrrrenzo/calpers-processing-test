# CalPERS Memo Extractor — Implementation Roadmap

> **Execution model: Clean Core, Dirty Workers**
>
> Each **bin** is designed to be handed to Claude Code as a single unit of work.
> Within each bin, Claude Code should **liberally spawn subagents** (Task tool with
> `subagent_type`) to keep the main conversation context minimal and focused on
> orchestration. The main agent reads the bin, delegates research and implementation
> to subagents, reviews their output, and stitches the results together.

---

## How to use this roadmap

1. **Work one bin at a time.** Tell Claude Code:
   *"Implement ROADMAP bin W1-B1"* (or whichever bin is next).
2. **Do not skip bins.** Later bins depend on earlier ones within the same wave,
   and later waves depend on earlier waves.
3. **Commit after each bin.** Each bin produces a shippable increment.
4. **Mark bins complete** by changing `[ ]` to `[x]` after the commit lands.

---

## Subagent instructions (for Claude Code)

When implementing any bin, follow this protocol:

### Research phase
- Spawn an **Explore** subagent to scan existing code, find relevant files,
  and understand current patterns before writing anything.
- Spawn a **Plan** subagent to design the implementation approach for the bin,
  referencing both the spec (`calpers_memo_extractor_spec.md`) and this roadmap.

### Implementation phase
- Spawn **general-purpose** subagents for each logically independent sub-task
  within the bin (e.g., "write the migration", "write the context module",
  "write the LiveView", "write the tests"). Run them **in parallel** when there
  are no dependencies between sub-tasks.
- Each subagent should receive:
  1. The relevant section of the spec (quote it or point to line numbers).
  2. The file paths it needs to read or create.
  3. Clear acceptance criteria from the bin description.

### Validation phase
- After implementation, spawn a **general-purpose** subagent to run
  `mix compile --warnings-as-errors`, `mix test`, and `mix format --check-formatted`.
- If validation fails, fix issues in the main context (small fixes) or delegate
  to a new subagent (larger fixes).

### Context hygiene
- **Never** paste large file contents into the main conversation. Use subagents
  to read, analyze, and summarize.
- **Never** do open-ended exploration in the main context. Delegate to Explore.
- The main agent's job is: read the bin → delegate → review → commit.

---

## Wave 1 — Project Skeleton & Data Layer

**Goal:** A running Phoenix app with database schema, migrations, and basic
CRUD — no AI, no Document AI, no extraction yet. The app boots, serves pages,
and stores memos in SQLite.

### [ ] Bin W1-B1: Phoenix project bootstrap

**What to do:**
1. Generate a new Phoenix project: `mix phx.new calpers_memo --database sqlite3 --live`
   inside the current directory (or restructure into the expected layout).
2. Verify `mix deps.get && mix compile` succeeds.
3. Verify `mix phx.server` boots and the default Phoenix page loads at localhost:4000.
4. Configure `config/dev.exs`:
   - Database path: `calpers_memo_dev.db`
   - WAL journal mode for SQLite.
5. Add the following to `mix.exs` deps (do NOT add `jido` / `jido_ai` yet — Wave 2):
   - `{:nimble_csv, "~> 1.2"}`
   - `{:req, "~> 0.5"}`
   - `{:goth, "~> 1.4"}`
6. Run `mix deps.get` again to confirm all deps resolve.

**Subagent strategy:**
- 1 general-purpose subagent: generate the Phoenix project and apply config tweaks.
- 1 general-purpose subagent (after): compile & boot verification.

**Acceptance criteria:**
- `mix compile --warnings-as-errors` passes.
- `mix test` passes (default Phoenix tests).
- `mix phx.server` starts without errors.

---

### [ ] Bin W1-B2: Database schema & migrations

**What to do:**
1. Create Ecto migrations for the three core tables (see spec §8.1):
   - `memos` — filename, file_path, file_hash, status (enum), page_count, error_message.
   - `extractions` — belongs_to memo, raw_document_ai (map/json), sections (map/json),
     summary (text), status (enum).
   - `field_extractions` — belongs_to extraction, field_name, extracted_value,
     confirmed_value, confidence (enum), source_page, source_bbox (map/json),
     status (enum), reviewed_at.
2. Add indexes per spec §8.2:
   - Unique index on `memos.file_hash`.
   - Index on `extractions.status`.
   - Index on `field_extractions.confidence`.
3. Run `mix ecto.migrate` and verify tables exist.

**Subagent strategy:**
- 1 general-purpose subagent: write all three migration files.
- 1 general-purpose subagent (after): run migrations and verify schema.

**Acceptance criteria:**
- `mix ecto.migrate` runs cleanly.
- `mix ecto.rollback --all` and `mix ecto.migrate` runs cleanly (round-trip).

---

### [ ] Bin W1-B3: Ecto schemas & context modules

**What to do:**
1. Create Ecto schemas (see spec §8.1):
   - `CalpersMemo.Memos.Memo`
   - `CalpersMemo.Extractions.Extraction`
   - `CalpersMemo.Extractions.FieldExtraction`
2. Create context modules with basic CRUD:
   - `CalpersMemo.Memos` — create_memo, get_memo!, list_memos, update_status,
     save_extraction, compute_file_hash (SHA-256).
   - `CalpersMemo.Extractions` — get_extraction!, list_field_extractions,
     update_field_extraction, confirm_extraction.
3. Write unit tests for each context function using ExUnit.

**Subagent strategy:**
- 1 general-purpose subagent: write schemas + context modules.
- 1 general-purpose subagent (parallel): write tests.
- 1 general-purpose subagent (after both): run tests.

**Acceptance criteria:**
- All context tests pass.
- `mix compile --warnings-as-errors` passes.

---

### [ ] Bin W1-B4: File upload (LiveView) & memo creation

**What to do:**
1. Create the upload LiveView at `/upload` (see spec §9.2):
   - Drag-and-drop PDF upload using Phoenix LiveView uploads.
   - Accept single or multiple PDF files.
   - Compute file hash on upload; reject duplicates with a flash message.
   - Save uploaded files to `priv/uploads/` (create the directory if needed).
   - Create a `Memo` record with status `:uploading` → `:processing`.
2. Add the route to the router.
3. Build a minimal but functional upload UI with Tailwind.
4. Write LiveView tests for the upload flow.

**Subagent strategy:**
- 1 Explore subagent: check existing Phoenix router/layout patterns.
- 1 general-purpose subagent: implement the LiveView + route.
- 1 general-purpose subagent (parallel): write LiveView tests.

**Acceptance criteria:**
- Can upload a PDF via the browser; file lands in `priv/uploads/`.
- Duplicate upload (same file hash) is rejected with an error message.
- `Memo` record is created in the database with correct status.

---

### [ ] Bin W1-B5: Memo list & basic dashboard

**What to do:**
1. Create the memo list LiveView at `/memos` (spec §9.1):
   - Filterable table of all memos with columns: filename, status, page_count,
     uploaded_at.
   - Link each row to `/memos/:id`.
2. Create the memo detail LiveView at `/memos/:id`:
   - Show memo metadata.
   - Show status badge.
   - Placeholder for extraction results (to be filled in Wave 2).
3. Create the dashboard LiveView at `/` (spec §9.3):
   - Counts of memos by status.
   - List of recent uploads with quick links.
   - Placeholder stats section.
4. Update the root layout/nav to include links to Dashboard, Upload, and Memos.
5. Write LiveView tests for list, detail, and dashboard.

**Subagent strategy:**
- 1 general-purpose subagent: implement all three LiveViews + routes.
- 1 general-purpose subagent (parallel): write tests.
- 1 general-purpose subagent (after): compile, format, test.

**Acceptance criteria:**
- Dashboard at `/` loads with memo counts.
- `/memos` shows the list of uploaded memos.
- `/memos/:id` shows memo details.
- All tests pass.

---

## Wave 2 — Document AI & Extraction Pipeline

**Goal:** Wire up GCP Document AI and the Jido agent pipeline. After this wave,
uploading a PDF triggers real extraction and produces structured data.

### [ ] Bin W2-B1: GCP Document AI integration

**What to do:**
1. Configure Goth in the supervision tree for ADC auth (spec §5.1):
   - Add `{Goth, name: CalpersMemo.Goth, source: {:default, []}}` to the
     application supervisor.
2. Create `CalpersMemo.DocumentAI` module (spec §5.4):
   - `process(pdf_bytes)` — calls Document AI REST endpoint, returns parsed result.
   - `parse_document_response(body)` — transforms the JSON response into
     `%DocumentResult{text, pages, blocks, tables, entities}`.
3. Define the `CalpersMemo.DocumentAI.DocumentResult` struct.
4. Create the runtime config for GCP project ID, processor ID, location
   (spec §11.1) — read from environment variables with sensible defaults.
5. Write tests using saved fixture JSON responses (do NOT call the real API in tests).

**Subagent strategy:**
- 1 Explore subagent: research Goth setup patterns and Document AI REST API shape.
- 1 general-purpose subagent: implement DocumentAI module + DocumentResult struct.
- 1 general-purpose subagent (parallel): write fixture-based tests.

**Acceptance criteria:**
- `CalpersMemo.DocumentAI.process/1` compiles and has a clear contract.
- Fixture tests pass: a saved Document AI JSON response is parsed into the correct struct.
- Goth is in the supervision tree (app boots without crashing even if credentials
  are not present — handle gracefully).

---

### [ ] Bin W2-B2: Jido setup & Section Classifier agent

**What to do:**
1. Add `jido` and `jido_ai` to `mix.exs` deps. Run `mix deps.get`.
2. Create `CalpersMemo.Agents.SectionClassifier` (spec §6.1):
   - Takes `document_text` and `layout_blocks`.
   - Uses LLM to classify sections into known types (spec §6.1 section type list).
   - Returns `%{sections: [%{type: atom, start: int, end: int, text: string}, ...]}`.
3. Configure the LLM provider for Jido (Gemini or Anthropic per spec §11.1).
4. Write tests with fixture document text and expected section classifications.

**Subagent strategy:**
- 1 Explore subagent: research Jido Action API, schema DSL, and LLM integration.
- 1 general-purpose subagent: implement the SectionClassifier.
- 1 general-purpose subagent (parallel): write tests with fixtures.

**Acceptance criteria:**
- `SectionClassifier` compiles and conforms to the Jido Action interface.
- Test with fixture input produces reasonable section classifications.

---

### [ ] Bin W2-B3: Field Extractor & Summarizer agents

**What to do:**
1. Create `CalpersMemo.Agents.FieldExtractor` (spec §6.1):
   - Takes classified sections from SectionClassifier output.
   - Extracts all target fields (spec §6.1 field table) per section.
   - Missing fields are marked as `:not_found`, NOT hallucinated.
   - Additional notable fields go in `additional_notes`.
2. Create `CalpersMemo.Agents.Summarizer` (spec §6.1):
   - Produces 3–5 paragraph executive summary from extracted fields + original text.
3. Write tests for both agents with fixture inputs.

**Subagent strategy:**
- 1 general-purpose subagent: implement FieldExtractor.
- 1 general-purpose subagent (parallel): implement Summarizer.
- 1 general-purpose subagent (parallel): write tests for both.

**Acceptance criteria:**
- Both agents compile and conform to Jido Action interface.
- Fixture tests pass with expected field extraction and summary structure.

---

### [ ] Bin W2-B4: Confidence Scorer & pipeline assembly

**What to do:**
1. Create `CalpersMemo.Agents.ConfidenceScorer` (spec §6.1):
   - Reviews each extracted field.
   - Assigns `:high`, `:medium`, or `:low` confidence.
   - Low-confidence fields will require mandatory review (spec §7.2).
2. Create `CalpersMemo.Pipeline` (spec §6.2):
   - Chains all four agents via `Jido.Workflow.Chain.run/1`.
   - Input: `DocumentResult` from Document AI.
   - Output: complete extraction with fields, summary, and confidence scores.
3. Write integration tests for the full pipeline with fixture data.

**Subagent strategy:**
- 1 general-purpose subagent: implement ConfidenceScorer + Pipeline.
- 1 general-purpose subagent (parallel): write integration tests.

**Acceptance criteria:**
- Full pipeline compiles and runs end-to-end with fixture data.
- Output contains classified sections, extracted fields with confidence scores,
  and an executive summary.

---

### [ ] Bin W2-B5: Async processing & PubSub wiring

**What to do:**
1. Add `Task.Supervisor` to the application supervision tree (spec §10.1).
2. Create `CalpersMemo.ProcessMemo` (spec §10.2):
   - `run_async(memo_id)` — spawns a task that runs the full pipeline:
     read PDF → Document AI → Pipeline → save extraction → update status.
   - Broadcasts status updates via PubSub at each step.
   - Handles errors gracefully (sets memo status to `:failed` with error message).
3. Wire the upload LiveView (W1-B4) to trigger `ProcessMemo.run_async/1`
   after successful upload.
4. Update the upload LiveView to subscribe to PubSub and show real-time
   progress: "Processing with Document AI..." → "Running extraction agents..."
   → "Ready for review".
5. Write tests for ProcessMemo (mock DocumentAI and Pipeline).

**Subagent strategy:**
- 1 general-purpose subagent: implement ProcessMemo + supervision tree changes.
- 1 general-purpose subagent (parallel): wire PubSub into existing upload LiveView.
- 1 general-purpose subagent (after both): write tests and validate.

**Acceptance criteria:**
- Uploading a PDF triggers async processing.
- The upload page shows real-time status updates.
- Failed processing sets the memo to `:failed` with an error message.
- Tests pass with mocked external services.

---

## Wave 3 — Verification Workflow

**Goal:** The human-in-the-loop verification UI is complete. Users can review,
correct, and confirm extracted data.

### [ ] Bin W3-B1: Verification LiveView (read-only view)

**What to do:**
1. Create the verification LiveView at `/memos/:id/verify` (spec §7.2):
   - Left panel: original PDF rendered inline (use `<iframe>` for v1;
     pdf.js can be added later — see spec §14 open question 3).
   - Right panel: list of extracted fields, each showing:
     - Field name.
     - Extracted value.
     - Confidence badge (color-coded: green/yellow/red for high/medium/low).
     - Source page number.
   - Executive summary section at the top.
   - Read-only for now (editing comes in W3-B2).
2. Add route and navigation link from memo detail page.
3. Write LiveView tests.

**Subagent strategy:**
- 1 Explore subagent: check existing LiveView layout and component patterns.
- 1 general-purpose subagent: implement the verification LiveView.
- 1 general-purpose subagent (parallel): write tests.

**Acceptance criteria:**
- `/memos/:id/verify` loads and displays extracted fields with confidence badges.
- PDF is displayed alongside extracted data.
- Extraction status transitions to `:in_review` when the page is opened.

---

### [ ] Bin W3-B2: Field editing, correction & confirmation

**What to do:**
1. Add per-field editing to the verification LiveView:
   - Each field has an "Accept / Edit" toggle (spec §7.2).
   - Editing a field sets its status to `:corrected` and stores the override
     in `confirmed_value`.
   - Accepting a field copies `extracted_value` to `confirmed_value` and sets
     status to `:accepted`.
2. Add the "Confirm All" button:
   - Disabled until all `:low` confidence fields have been individually reviewed
     (accepted or corrected).
   - Clicking it sets the extraction status to `:confirmed`.
3. Add diff view for corrected fields (show original vs. override).
4. Store `reviewed_at` timestamp for each field action.
5. Write comprehensive LiveView tests covering:
   - Accept flow.
   - Correct flow (edit + save).
   - Confirm All (enabled/disabled logic).
   - Audit trail (confirmed_value, reviewed_at stored correctly).

**Subagent strategy:**
- 1 general-purpose subagent: implement field editing + Confirm All logic.
- 1 general-purpose subagent (parallel): implement diff view component.
- 1 general-purpose subagent (after both): write tests.

**Acceptance criteria:**
- Can accept individual fields.
- Can edit and correct individual fields.
- Confirm All is disabled until all low-confidence fields are reviewed.
- Confirm All transitions extraction to `:confirmed`.
- Audit trail is correctly stored.

---

### [ ] Bin W3-B3: Source highlighting & PDF navigation

**What to do:**
1. Add a "Show source" button per extracted field (spec §7.2):
   - Uses bounding box data from Document AI (`source_page`, `source_bbox`).
   - Clicking it scrolls/navigates the PDF panel to the relevant page.
   - For the iframe approach: change the iframe src to include a page anchor.
   - Optionally add a visual highlight overlay (stretch goal for this bin).
2. Write tests to verify the source button renders and targets the correct page.

**Subagent strategy:**
- 1 general-purpose subagent: implement source highlighting + PDF navigation.
- 1 general-purpose subagent (parallel): write tests.

**Acceptance criteria:**
- "Show source" button appears for fields with bounding box data.
- Clicking it navigates the PDF viewer to the correct page.

---

## Wave 4 — Portfolio Views, Search & Export

**Goal:** The analysis layer is complete. Confirmed data powers portfolio views,
search, and CSV/JSON export.

### [ ] Bin W4-B1: Portfolio context module & query layer

**What to do:**
1. Create `CalpersMemo.Portfolio` context module (spec §8.4):
   - `list_commitments(filters)` — pivots field_extractions into one map per memo.
   - `commitments_by_year(filters)` — aggregates by year and asset class.
   - `fee_comparison(filters)` — parses fee text into numeric values where possible.
2. Implement the filter params: year range, asset class, manager.
3. Write thorough tests with seeded confirmed extraction data spanning multiple
   years and asset classes.

**Subagent strategy:**
- 1 general-purpose subagent: implement Portfolio context module.
- 1 general-purpose subagent (parallel): write seed data helpers + tests.

**Acceptance criteria:**
- All three query functions return correctly shaped data.
- Filters narrow results as expected.
- Pivot logic (row-per-field → column-per-memo) is correct.
- Tests pass with seeded data.

---

### [ ] Bin W4-B2: Portfolio overview & commitments table views

**What to do:**
1. Create Portfolio Overview LiveView at `/portfolio` (spec §9.4):
   - Annual commitment totals (bar chart or simple HTML table for v1).
   - Asset class allocation breakdown.
   - Active managers count per year.
   - Year selector to filter sub-views.
   - Shared filter bar (year range, asset class, manager).
2. Create Commitments Table LiveView at `/portfolio/commitments` (spec §9.4):
   - Sortable table: fund name, manager, asset class, commitment amount,
     vote date, fund term, link to source memo.
   - Click-to-sort on column headers.
   - Filter by year range, asset class, manager, commitment size.
   - Group-by toggle: year, asset class, or manager with subtotals.
3. Add routes and navigation.
4. Write LiveView tests for filtering, sorting, and grouping.

**Subagent strategy:**
- 1 general-purpose subagent: implement Portfolio Overview LiveView.
- 1 general-purpose subagent (parallel): implement Commitments Table LiveView.
- 1 general-purpose subagent (after both): write tests.

**Acceptance criteria:**
- `/portfolio` shows aggregate data from confirmed extractions.
- `/portfolio/commitments` shows sortable, filterable commitment table.
- Filters work across both views.
- Tests pass.

---

### [ ] Bin W4-B3: Fee analysis & performance views

**What to do:**
1. Create Fee Analysis LiveView at `/portfolio/fees` (spec §9.4):
   - Fee comparison table: fund name, management fee, carried interest,
     hurdle rate, fund term.
   - Original text shown as tooltip, parsed numeric shown in column.
   - Outlier flagging (outside IQR for asset class + vintage).
2. Create Performance LiveView at `/portfolio/performance` (spec §9.4):
   - Target return comparison table: fund name, target net IRR, benchmark.
   - Simple distribution visualization (histogram or dot plot, can be HTML-based).
3. Add routes and navigation.
4. Write LiveView tests.

**Subagent strategy:**
- 1 general-purpose subagent: implement Fee Analysis LiveView.
- 1 general-purpose subagent (parallel): implement Performance LiveView.
- 1 general-purpose subagent (after both): write tests.

**Acceptance criteria:**
- `/portfolio/fees` displays fee comparison with parsed numerics and tooltips.
- `/portfolio/performance` displays target returns and benchmarks.
- Outlier flagging works correctly.
- Tests pass.

---

### [ ] Bin W4-B4: Search & export

**What to do:**
1. Create Search LiveView at `/search` (spec §9.1):
   - Full-text search across confirmed extractions.
   - Search results show matching memos with highlighted matching fields.
   - Link to memo detail from each result.
2. Create Export controller at `/export` (spec §9.5):
   - CSV download via NimbleCSV: flat export, one row per memo.
   - JSON download: structured export preserving nested data.
   - Both formats respect current filter state (passed as query params).
3. Add download buttons to portfolio views that carry current filter state.
4. Add routes and navigation.
5. Write controller tests for export and LiveView tests for search.

**Subagent strategy:**
- 1 general-purpose subagent: implement Search LiveView.
- 1 general-purpose subagent (parallel): implement Export controller + NimbleCSV logic.
- 1 general-purpose subagent (after both): write tests.

**Acceptance criteria:**
- `/search` returns relevant results for text queries.
- CSV export downloads correctly formatted file.
- JSON export downloads correctly structured file.
- Export respects filter params.
- Tests pass.

---

## Wave 5 — Integration, Polish & Hardening

**Goal:** End-to-end testing, UI polish, error handling, and documentation.

### [ ] Bin W5-B1: End-to-end pipeline testing

**What to do:**
1. Obtain 2–3 publicly available CalPERS investment memos from board meeting
   archives (or create realistic synthetic fixtures).
2. Write end-to-end tests that process these memos through the full pipeline:
   - Upload → Document AI (mocked with saved responses) → Agent pipeline →
     Extraction → Verification → Confirmation.
3. Assert that extracted fields match expected values.
4. Assert that confidence scoring correctly flags ambiguous fields.
5. Assert that the portfolio views correctly incorporate the confirmed data.

**Subagent strategy:**
- 1 Explore subagent: find/create realistic test fixtures.
- 1 general-purpose subagent: write end-to-end test suite.
- 1 general-purpose subagent (after): run full test suite and fix failures.

**Acceptance criteria:**
- End-to-end tests pass with fixture data.
- Pipeline handles varied memo formats without crashing.
- Confidence scoring regression tests pass.

---

### [ ] Bin W5-B2: Error handling & edge cases

**What to do:**
1. Audit all modules for error handling:
   - Document AI API errors (timeout, auth failure, quota exceeded).
   - Jido agent failures (LLM errors, malformed output).
   - Upload edge cases (non-PDF files, corrupted PDFs, empty files, huge files).
   - Database constraint violations.
2. Add user-facing error messages for all failure modes.
3. Ensure failed memos can be retried (add a "Retry" button on failed memos).
4. Write tests for each error scenario.

**Subagent strategy:**
- 1 Explore subagent: audit all modules for unhandled error paths.
- 1 general-purpose subagent: implement error handling fixes + retry logic.
- 1 general-purpose subagent (parallel): write error scenario tests.

**Acceptance criteria:**
- No unhandled crashes for known error scenarios.
- User sees clear error messages.
- Failed memos can be retried.
- Error tests pass.

---

### [ ] Bin W5-B3: UI polish & navigation

**What to do:**
1. Polish the Tailwind UI across all views:
   - Consistent spacing, typography, and color scheme.
   - Responsive layout (works on laptop-sized screens at minimum).
   - Loading states and spinners for async operations.
   - Flash messages for user actions (upload success, confirmation, errors).
2. Finalize navigation:
   - Sidebar or top nav with links to all main sections.
   - Breadcrumbs on detail pages.
   - Active state on current nav item.
3. Add a favicon and app title.

**Subagent strategy:**
- 1 Explore subagent: audit current UI state across all views.
- 1 general-purpose subagent: implement UI polish changes.
- 1 general-purpose subagent (after): visual review via test compilation.

**Acceptance criteria:**
- All pages have consistent styling.
- Navigation works across all routes.
- Loading states are present for async operations.
- `mix compile --warnings-as-errors` still passes.

---

### [ ] Bin W5-B4: Dashboard stats & final integration

**What to do:**
1. Complete the dashboard (`/`) with live aggregate stats (spec §9.3):
   - Total commitment amounts by asset class (from confirmed data).
   - Fee distribution summary.
   - Link to portfolio views from stat cards.
2. Ensure PubSub updates refresh the dashboard in real-time when new memos
   are confirmed.
3. Run the full test suite and fix any remaining failures.
4. Run `mix format`, `mix credo` (if added), and `mix dialyzer` (if added).

**Subagent strategy:**
- 1 general-purpose subagent: implement dashboard stats.
- 1 general-purpose subagent (after): full test suite run + cleanup.

**Acceptance criteria:**
- Dashboard shows live stats from confirmed data.
- Full test suite passes.
- Code is formatted and compiles without warnings.

---

## Summary

| Wave | Bins | Focus |
|------|------|-------|
| **W1** | B1–B5 | Phoenix skeleton, DB, upload, memo CRUD |
| **W2** | B1–B5 | Document AI, Jido agents, extraction pipeline |
| **W3** | B1–B3 | Verification workflow (review, edit, confirm) |
| **W4** | B1–B4 | Portfolio views, search, CSV/JSON export |
| **W5** | B1–B4 | E2E tests, error handling, UI polish, final integration |

**Total: 5 waves, 21 bins.**

Each bin is sized to be completable in a single Claude Code session and produces
a working, testable increment. Work sequentially within a wave; waves must be
completed in order.
