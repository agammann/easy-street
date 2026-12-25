# Easy Street

**Big ideas. Your own way.**

Turn reading you already have into an editable personal course. Upload a PDF, DOCX, or text file, inspect its extraction, choose your modules and assessments, approve the outline, and generate one module at a time.

## Try a course without a key

[Try the interactive browser preview](https://project-demos.alx21.chatgpt.site/easy-street/) using the fictional garden chapter. No installation, model or API key required.

<details>
<summary>Take a two-minute saved course · Small Garden Watering · No installation</summary>

**Your goal** is to decide which pots to water in a fictional courtyard and leave a useful note for the next gardener.

**Lesson 1 · Look below the surface**

Dry soil on top can hide moisture. Check about two centimeters down in each pot. If it feels moist, wait and check again later. If it feels dry, water that pot.

**Lesson 2 · Water and record**

Water slowly near the soil so it can soak in. Stop when water starts to flow from the drainage holes. Record the date, soil observation and action for each pot.

**Your turn**

On Monday both pots look dry. At two centimeters, the mint feels moist and the basil feels dry. Write two log entries. Should you repeat the same actions on Tuesday?

<details>
<summary>Check your work</summary>

- Monday, mint, moist at two centimeters, waited.
- Monday, basil, dry at two centimeters, watered slowly until drainage began.

Check both pots again on Tuesday. Wind and sunlight can change how fast each pot dries.

</details>

[Read the original chapter](backend/sample/chapter.txt)

</details>

**Try the offline demo in the app**

[Start the downloaded app](#download-and-start) or [build from source](#build-from-source). Open http://127.0.0.1:8000 and leave provider settings empty.

1. Choose **Try the sample chapter**.
2. Inspect the passages, then **Looks good. Shape my course**.
3. Keep **Offline demo** selected, choose your counts, and **Preview my outline**.
4. **Required before generation** — review the outline and assessment placement. Check **I approve this proposed outline and understand this is an offline demo.** Select **Review cost & generate**, verify **$0.00**, then select **Approve & generate**.
5. When generation finishes, select **Review my course**. You can optionally inspect **Show source**, edit a section or use **Export course** to save **Learner HTML**. Close the source dialog before exporting.

The demo uses prewritten content for the included original garden chapter. It demonstrates the workflow, not live model quality. Your own material can be uploaded and outlined locally without a key; provider generation needs your key.

![An open book becomes a road through colorful hills](frontend/public/learning-road.png)

Easy Street is free, MIT-licensed software that runs on your computer. **Bring your own OpenAI or Nebius Token Factory API key and pay the selected provider directly for live generation.** OpenAI remains the default for normal installations. The included offline demo needs no key.

The default branch includes the Nebius/NVIDIA Nemotron adaptation merged in [PR #1](https://github.com/agammann/easy-street/pull/1). The earlier v1.0.1 download supports OpenAI. The separate [private judging demo](https://easy-street-agammann-2026.fly.dev) has its own access requirements and deployed revision. The [judging verification record](docs/hackathon/VERIFICATION.md) identifies which versions and provider calls were tested.

The repository defines a [judging retirement workflow](docs/hackathon/AUTO_SHUTDOWN.md) with a date gate at **December 15, 2026, 12:30 p.m. PST**. On November 17, GitHub reported the schedule as manually disabled. The date gate remains in the definition, but scheduled retirement requires an enabled workflow. Export temporary work before judging ends.

## Features

- **1–6 modules**, with a proposed syllabus, course and module objectives, introductions, source-linked readings, notes, and announcements.
- **0–6 written assignments and 0–6 quizzes as course-wide totals**, with at most two of each per module. Assignments include rubrics; quizzes contain 1–5 questions with separate answers and explanations.
- Editable module titles, objectives, assessment placement, and source selection, with coverage and repetition warnings before approval.
- Source inspection, section editing/reordering/regeneration, version history and restore, course archive/unarchive, and JSON course import.
- Printable learner HTML, a separate answer key, and a structured JSON backup.
- Local PDF, DOCX, and UTF-8 TXT extraction; optional explicit local OCR for selected PDF pages.
- Per-course OpenAI or Nebius selection in local installations. The Nebius adapter uses NVIDIA Nemotron for generation and a separate source-support review.

Source checks and a separate model review can miss unsupported claims. Read the source and review generated content before relying on it or sharing it. Objectives, activities, schedules, and rubrics are proposals, not textbook policies or accreditation. See [hackathon branch verification](docs/hackathon/VERIFICATION.md) and [the earlier release report](COMPLETION_REPORT.md).

## Download and start

Download the named **easy-street-…zip** application asset from the [latest release](https://github.com/agammann/easy-street/releases/latest) and extract it into a writable folder. This archive includes the built interface. The GitHub **Source code** archive requires the developer setup below.

1. Install **Python 3.12** from [python.org](https://www.python.org/downloads/). Include the Python launcher on Windows.
2. Open the extracted `easy-street` folder. On Windows double-click **Easy Street.cmd**. On macOS open **Easy Street.command**, or use the terminal command below. On Linux, open a terminal in that folder and run `python3.12 launch.py`.
3. The first run creates a private `.venv` environment and downloads pinned Python dependencies. This setup needs internet access; later starts reuse it.
4. The app opens at **http://127.0.0.1:8000**. Keep the terminal open while using it. Press **Ctrl+C** there to stop.

From the app folder, the equivalent commands are:

```powershell
# Windows PowerShell
py -3.12 launch.py
```

```sh
# macOS / Linux
python3.12 launch.py
```

If `python3.12` is unavailable but `python3 --version` reports 3.12, use `python3`. Open a new terminal after installing Python if its command is not found. No PowerShell activation script or execution-policy change is needed. The launcher supports `--no-browser` and `--setup-only`.

### Configure your own provider and budget

Stop the app before changing configuration. For **OpenAI**, run this from the app folder:

```powershell
# Windows
py -3.12 launch.py --configure
```

```sh
# macOS / Linux
python3.12 launch.py --configure
```

The terminal prompt hides the OpenAI key and saves it in ignored `.env.local`. It also accepts a cumulative local budget in USD; Enter keeps an existing value.

For **Nebius Token Factory**, use an application download from v1.0.2 onward or [build the default branch](#build-from-source). After the launcher's first-run setup, run the masked helper from the app folder:

```powershell
# Windows
.\.venv\Scripts\python.exe scripts/configure_nebius.py
```

```sh
# macOS / Linux
.venv/bin/python scripts/configure_nebius.py
```

It saves only `NEBIUS_API_KEY` in ignored `.env.local`, preserves other settings, and makes no API request. It does not create an account, claim credits, add a payment method, or change the allowance. A Token Factory API key is separate from a Nebius cloud/IAM credential. Use an account authorized for the selected model. Follow the provider's [official setup documentation](https://docs.tokenfactory.nebius.com/quickstart); account/billing agreements are the account owner's decision.

Restart the app and check **Settings** for each provider's configured-key indicator and pricing. Choose a provider in **Generation mode** when creating a course. Existing courses keep their provider, and an unavailable provider does not silently switch to another one. To make Nebius the initial choice for new local courses, set the non-secret `EASY_STREET_PROVIDER=nebius` in `.env.local`; omit it or set `openai` to keep OpenAI as the default. The original sample initially offers **Offline demo** locally.

The default cumulative allowance is **$1 for the local database across both providers**, rather than per course, provider, or day. Change `EASY_STREET_BUDGET_USD` deliberately in the backend environment or private `.env.local` using a trusted editor. The OpenAI configuration helper can also change this allowance while leaving its key prompt blank. A larger allowance permits more spending; it does not purchase provider credits or impose a provider billing cap.

In Codex, its secure OpenAI key setup flow is also supported. Advanced users may supply `OPENAI_API_KEY`, `NEBIUS_API_KEY`, and the non-secret settings directly in the backend environment. The local entry point loads `.env.local`, then `.env`, without replacing existing process environment values. [.env.example](.env.example) contains no credentials; copy it only when `.env.local` does not already exist.

Never paste provider keys into chat, courses, the browser interface, issues, or source code. There is no browser provider-key form. Keys are not stored in SQLite, browser storage, or exports. Protect `.env.local` with your operating-system account and backup practices. The setup helpers save configuration without generating a course or spending inference credits.

## Planning and recovery

**Upload → Review extraction → Set options → Approve outline → Generate → Review/edit → Export.** Counts are course-wide totals. Each module supports at most two assignments and two quizzes, so higher totals may require more modules. Adjust their placement without changing the totals.

Each module uses at most **24,000 source characters and 512 evidence excerpts**. Longer source partitions are sampled across their span; omissions are reported before approval. Unselected material is not covered. You can adjust source selection and assessment placement before the first module is generated. After generation begins, those structural choices are locked; titles and objectives remain editable. Complete coverage of an arbitrary book is not promised.

Generation proceeds by module, persisting completed stages and caching outputs by source, settings, model, and prompt version. Section regeneration preserves unrelated manual edits. Changed learning content marks related assessments for review.

After a refresh or restart, select the course in **My courses** to recover its latest job. A safe interrupted job offers **Resume safely**, reusing completed stages. An **uncertain** job cannot automatically resume because repeating it could duplicate a paid request; its remaining reservation stays held. Check the provider dashboard before deliberately starting new work. Cancellation stops later work but may not stop or avoid charges for an in-flight request.

### Backups, versions, and archives

- Export course JSON, then use **Import JSON backup** in My courses to restore it as a new course. Import never overwrites another course and marks imported content for review. JSON includes answers, short evidence quotes, and locations for selected or cited passages; unused source locations, the original file, and complete extracted text are excluded. Reattaching the exact original restores its full extraction.
- Imported courses can be read, edited, and exported without their original. To inspect complete evidence or regenerate, use **Restore original source** and select the exact original file; its hash and extraction identity must match. OCR-derived sources also need the optional OCR tools, and recognition changes after a tool upgrade may prevent a match.
- For a completed imported or restored course, choose **Review outline**, approve the checkbox, then **Approve outline & return** before regenerating a section. For an unfinished course, choose **Continue remaining modules**, approve the checkbox, then **Review cost & continue**.
- To restore older work, choose **Version history**, select a version, then **Restore this version**. The current version is saved first, so restoration can be reversed.
- Archived courses stay on this device: choose **Archived**, then **Unarchive** to bring one back. Archiving does not erase data or release uncertain reservations.

Local state is in `data/` by default; `EASY_STREET_DATA_DIR` selects another location. For a complete workspace backup, stop the server and back up the entire data directory, including its database and originals. Course JSON is not a full workspace backup. Keep secrets separate from shared backups.

To upgrade, stop the old app, extract the new release into a new folder, and copy `data/` and your private `.env.local` into it. Keep the old folder until saved courses are verified. Do not copy `.venv`; the launcher creates a new one. Preserve custom data-directory configuration instead of copying data twice. Run only **one backend process per data directory**.

## Optional local OCR

Readable PDFs need no OCR. For scanned or poorly extracted pages, the preview shows pages that may need it. OCR is optional, English-only, explicitly selected, and local: **no paid vision service is used**.

Install Tesseract with English language data using its [installation documentation](https://tesseract-ocr.github.io/tessdoc/Installation.html), then install the optional renderer:

```powershell
# Windows, after Tesseract is installed and on PATH
.\.venv\Scripts\python.exe -m pip install -r backend/requirements-ocr.txt
```

```sh
# macOS, with Homebrew already installed
brew install tesseract
.venv/bin/python -m pip install -r backend/requirements-ocr.txt

# Ubuntu / Debian
sudo apt-get install tesseract-ocr tesseract-ocr-eng
.venv/bin/python -m pip install -r backend/requirements-ocr.txt
```

Restart the app, choose up to five pages in the preview, and run local OCR. Changed page selections or recognition output create a separate extraction; identical selections and output reuse the saved extraction. Keep prior page selections to retain their recognized text. Existing course evidence is preserved. When reopening an older source, select its PDF again to OCR it. Review recognized text carefully; formulas, handwriting, tables, and complex layouts remain unreliable.

## Privacy and spending

In a normal installation, original files, extraction, outlines, courses, versions, jobs, and usage stay local. Approving generation sends selected excerpts and course instructions to the course's chosen provider; a separate support review receives the relevant source and generated content. Both adapters request `store=False`, and provider processing remains subject to the account's applicable policies. That request option is not a contractual zero-retention guarantee. Generation has no web search, outside retrieval, or execution tools. Uploaded text, outlines, and existing generated sections are treated as untrusted data.

The app checks counts, source identifiers, and exact quotations, then asks the provider to assess support. A valid quotation does not prove that every claim follows from it. Missing support and detected conflicts are flagged, but the reviewer is fallible. Human review remains necessary.

| Provider | Pinned model | Application pricing snapshot |
| --- | --- | --- |
| OpenAI, the local default | `gpt-4.1-mini` | October 15, 2026: $0.40/million input, $0.10/million cached input, $1.60/million output tokens |
| Nebius Token Factory | `nvidia/nemotron-3-super-120b-a12b` | October 16, 2026: $0.30/million input, $0.90/million output tokens; no cached-token discount assumed |

Sources: [OpenAI model pricing](https://developers.openai.com/api/docs/models/gpt-4.1-mini), [Token Factory catalog/pricing](https://tokenfactory.nebius.com/). Recheck availability and rates before enabling a provider. Estimates include generation and verification and conservatively use the full input rate. Recorded costs use provider-reported tokens and are estimates, not invoices. A malformed response can still consume tokens; known usage remains recorded.

The app reserves estimated costs and checks the allowance before each call. Automatic SDK retries are disabled for both providers. **Local allowances are not provider-enforced billing caps.** An ambiguous outcome remains reserved instead of being silently repeated. The normal server binds to localhost and checks Host/Origin requests. It is a personal workspace without multi-user authentication; use the separate judging entry point for an approved hosted deployment.

## Separate private judging configuration

The Nebius × NVIDIA adaptation targets **Best Apps and Agents**. Its hosted entry point is `backend.judging_app:app`, separate from local `backend.app:app`. It never loads a developer's local environment files. An operator-funded Nebius key belongs only in the approved host's runtime secret manager or environment. Judges use a private application access code and never need a provider key or payment.

The gateway creates separate temporary workspaces and caches for visitors, adds deletion and expiration cleanup, and meters all Nebius calls through a persistent operator ledger. Prepared limits include a 5 MiB upload, one readable chapter of at most 100,000 characters/1,000 passages, up to three modules and three of each assessment, a $0.50 session allowance, and two concurrent provider calls. Hosted PDF parsing also bounds stream expansion and page-tree work; larger documents belong in a normal local installation. The one-click **Generate sample with Nebius** action sends the original licensed chapter through the real provider path when access and approved funding are configured. **Try the sample chapter** opens the extraction/outline workflow for manual configuration. The separate **Offline demo** remains prewritten and clearly labeled.

The approved [judging demo](https://easy-street-agammann-2026.fly.dev) is deployed from `0c010c0`, including the retention wording and Fly configuration fixes. It requires a private application code, which is supplied in Devpost's judge/organizer-only testing attachment; judges never need a provider key or payment. Hosted generation and the full workflow were exercised on the preceding runtime; the replacement passed checks of the updated notices, preserved content, and mobile layout without another provider call. The active workspace expires after 24 hours; server backups may persist after deletion. See the [judge access guide](docs/hackathon/JUDGE_ACCESS.md) and [revision-specific verification](docs/hackathon/VERIFICATION.md).

The raw hosted sample remains **needs review**. Corrections were saved in a second copy while preserving the original result, and owner content review is pending. Exact quotations and automated checks do not guarantee that every claim follows from the chapter.

[Verification](docs/hackathon/VERIFICATION.md) records the dated availability and operator-attention checks, including confirmed incident and recovery emails. The emergency inference cutoff pauses generation and needs operator intervention. See [operations](docs/hackathon/COSTS_AND_OPERATIONS.md) for budget and hosting details. The [public 2:23 demo video](https://youtu.be/32g2rKhPAuE) and [submitted Devpost entry](https://devpost.com/software/easy-street) document the judging adaptation.

Start with the [architecture](docs/hackathon/ARCHITECTURE.md), [costs and operations](docs/hackathon/COSTS_AND_OPERATIONS.md), [judge access guide](docs/hackathon/JUDGE_ACCESS.md), and [rules checklist](docs/hackathon/ELIGIBILITY.md). The [Fly configuration](deploy/fly.toml), [Render alternative](deploy/render.yaml), [Devpost entry record](docs/hackathon/DEVPOST_DRAFT.md), [video script](docs/hackathon/VIDEO_SCRIPT.md), and [license review](docs/hackathon/LICENSE_REVIEW.md) describe the deployed arrangement and remaining review gates. Do not expose a normal local workspace by changing its bind address.

## Build from source

Developers need Git, Python 3.12, pnpm 10, and Node.js 22.22.2 or later in the 22.x line, 24.15.0 or later in the 24.x line, or 26 or newer. Release ZIP users do not need Node.js.

Build from the default `main` branch for both local providers. These commands start the personal local workspace. The judging gateway has separate credentials and deployment instructions.

```powershell
git clone https://github.com/agammann/easy-street.git
Set-Location easy-street
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements-lock.txt
npm.cmd install --global pnpm@10
Set-Location frontend
pnpm.cmd install --frozen-lockfile
pnpm.cmd build
Set-Location ..
.\.venv\Scripts\python.exe start.py
```

```sh
git clone https://github.com/agammann/easy-street.git
cd easy-street
python3 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements-lock.txt
npm install --global pnpm@10
cd frontend
pnpm install --frozen-lockfile
pnpm build
cd ..
.venv/bin/python start.py
```

Use Python 3.12 for `python3`. Open http://127.0.0.1:8000 manually for `start.py`. For development, stop it, run `.venv/bin/python -m uvicorn backend.app:app --host 127.0.0.1 --port 8000`, and run `pnpm dev` in `frontend/` in a second terminal. On Windows use `.\.venv\Scripts\python.exe` and `pnpm.cmd`. Open http://127.0.0.1:5173. Vite proxies the API to the one Python backend. Rebuild before returning to production startup.

## Tests

```powershell
# Windows, from the repository root
.\.venv\Scripts\python.exe -m pytest backend/tests tests/integration
Set-Location frontend
pnpm.cmd test
pnpm.cmd build
Set-Location ..
.\.venv\Scripts\python.exe scripts/smoke_startup.py
```

On macOS/Linux use `.venv/bin/python`, `cd`, and `pnpm` in equivalent commands. Stop the backend before the startup smoke test; it requires port 8000. It uses an isolated temporary copy without keys or saved data and checks assets, extraction, offline generation, exports, and restart persistence. These tests make no paid calls. The real OCR test runs when optional tools are available, otherwise it is explicitly skipped.

[GitHub Actions](https://github.com/agammann/easy-street/actions) runs Ubuntu, Apple Silicon macOS 15, and Intel macOS 15 separately. It packages the download and checks fresh installation from the ZIP without building the frontend. Ubuntu installs optional tools for a real OCR test. Run it from any computer using **Actions → Check Easy Street → Run workflow**.

See [COMPLETION_REPORT.md](COMPLETION_REPORT.md) for the published v1.0.0 results and [the contest change record](docs/hackathon/CONTEST_CHANGES.md) for this branch's evidence. Routine new provider and isolation tests use mocks; a successful mock or zero-funded container test does not establish live Nebius generation. Hosted macOS checks do not establish interactive Safari or desktop-installer behavior. API details are in [backend/API_CONTRACT.md](backend/API_CONTRACT.md).

## Troubleshooting and limits

- **Missing Python:** install Python 3.12 and reopen the terminal. Linux may also need its Python venv package.
- **Missing frontend:** download the named Easy Street application ZIP or build the frontend using the source instructions.
- **Port 8000 occupied:** stop the other backend with Ctrl+C; use only one server per data directory.
- **Dependency setup failed:** check internet access and Python version, then rerun. Keep lockfiles intact.
- **No configured key:** run the masked helper for the selected provider, check provider access/billing, and restart. Settings shows each provider separately. Offline demo remains available.
- **Budget exhausted:** inspect Settings and uncertain reservations before increasing the limit.
- **Unreadable source:** use a clearer file or explicit local OCR. Encrypted PDFs, legacy `.doc`, macros, and embedded DOCX objects are unsupported.
- **Review needed:** inspect source evidence and correct unsupported wording. A different source file needs a new course.
- **Cross-origin blocked:** use documented localhost URLs and ports; do not disable protections for embedding elsewhere.

Normal local limits: **15 MiB uploads, 100 PDF pages, 250,000 extracted characters**, additional DOCX archive/XML expansion limits, and five selected OCR pages per upload. The judging configuration has smaller temporary-workspace limits described above. General hosted accounts, LMS integration, automatic grading, providers beyond the implemented OpenAI/Nebius adapters, and unrestricted full-book generation remain outside this branch's scope.

Use material you have permission to process. Learner HTML is the sharing format when answers must remain separate; JSON and answer keys include answers. Exports omit complete source documents but may include short quotations.

Project source is MIT licensed. Dependencies keep their own licenses; see [dependency notes](docs/DEPENDENCIES.md) and [built-interface notices](THIRD_PARTY_NOTICES.txt). Easy Street is a working product name; domain and trademark availability have not been verified.
