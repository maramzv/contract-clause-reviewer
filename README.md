# Clautra

Junior associates reviewing contracts for a deal search every agreement for the same clauses and copy the wording and page into a table by hand. When a search finds nothing, they can't tell whether the clause isn't there or they missed it, and a senior lawyer will still ask, "Where does the contract say that?"

Clautra reads a batch of contracts, shows the exact wording and page for five clause types, and marks everything it couldn't find "Not found, review required," which means a person must search that contract for it, because an empty result does not prove the clause is absent.

*Formerly "Contract Clause Extraction and Review." The roles come from the ImmunityBio, Cantor Fitzgerald and Andrews Myers postings we studied.*

**Owners:** Kerrian Gordon and Mara Munoz

To try it, go to [Run it](#run-it). The source of truth is the [final PRD](docs/02-prd/FINAL%20-%20Contract%20Clause%20Extraction%20and%20Review%20-%20%20PRD%20-%20Kerrian%20Gordon%20%26%20Mara%20Munoz.md) (the product requirements document). This README summarizes it and the code in `src/`. If they disagree, the PRD wins.

## The problem

Junior associates and contracts paralegals reviewing a batch of contracts for diligence repeat the same work: find the same clause types in every agreement, copy quotations and page references into a spreadsheet, and wonder whether an empty keyword search means the clause is truly absent. Senior lawyers then ask "where does the contract actually say that?" before trusting the table.

These pain points are **hypotheses**, not established facts. No posting says that finding clauses is the slow step, and the time saved has not been measured. The persona (Maya, a junior associate reviewing 30 contracts before an acquisition) is illustrative.

## What it does

Clautra reads a batch of contracts and, for five clause types, shows the exact wording and page for every clause it finds. It marks everything it could not find for a person to check, and it carries any question for a senior lawyer along with the answer.

- **See the exact words and the page.** Each finding is a quotation copied from the contract with its page number, so you can check it against the contract instead of trusting a summary.
- **Never mistake a blank for "not there."** Every clause type is either found or marked "Not found, review required," and removing a false match restores that flag.
- **Keep or remove each finding.** You accept or remove each suggestion, and can restore one you removed. Removed findings stay in the export, so there is a record of what you rejected.
- **Ask your senior lawyer.** Flag a question on any finding. The senior lawyer reads it beside the passage and answers on their own page, and the question and answer go into the export.
- **One table for the whole batch.** Upload many contracts at once and download one CSV to hand on.

**Screenshots** (frames from the 2:52 demo recording, on public contracts):

![The overview: ten contracts by five clause types, with each finding or gap visible](docs/images/clautra-overview.jpg)
*The overview: every contract and clause type is a found passage to review or a flagged gap.*

![Reviewing one finding next to the contract text, with Accept, Remove and Ask senior](docs/images/clautra-review.jpg)
*Reviewing a finding: the quotation and page on the left, the highlighted passage in the contract on the right.*

![A gap with the senior lawyer's answer shown under the junior associate's question](docs/images/clautra-senior-answer.jpg)
*A question to the senior lawyer, answered beside the passage.*

The 2:52 demo recording is in the repo at [`src/static/video/clautra_demo.mp4`](src/static/video/clautra_demo.mp4).

## Two guarantees

- **100% verbatim quotations.** A quotation is shown only if it is found word for word in the contract after whitespace normalization (minimum 15 characters). Anything else is dropped.
- **100% visible gaps.** Any contract and category pair without a verified finding is labeled "not found, review required" or "failed to process". A missing result is never treated as a confirmed absence.

## How it works

1. Upload contracts (PDF or text) and choose the clause categories to check.
2. The system finds candidate passages and keeps only quotations that appear **word for word** in the contract.
3. Maya sees each finding with its quotation, page and status, then **accepts** it, **removes** it, or **restores** a removed one. She can also flag a question on a finding for the senior lawyer, who answers it on the Senior lawyer page without changing her decisions.
4. Download the reviewed table as CSV with the columns document, category, quote, page, review, question, answer, found_by and decided_by. Removed findings stay in the file with the review column set to `removed`, and each category with no verified finding appears as a bracketed row such as `[Not found, review required]` or `[Failed to process]`.

Each run in the app creates a new review named by the time of the run.

**Checklist categories (mapped to CUAD labels):**

| Category | CUAD label |
|---|---|
| Assignment | Anti-Assignment |
| Change of control | Change Of Control |
| Termination for convenience | Termination For Convenience |
| Renewal | Renewal Term |
| Governing law | Governing Law |

**Each category in each contract ends in one of three visible states:** Found · Not found, review required · Failed to process. If every finding in a category is removed, it goes back to "Not found, review required", so removing a false match never reads as a confirmed absence.

## Scope

**P0 means committed for the build window, P1/P2 means optional extras.** **P0:** multi-file upload, failed-file reporting with reason, category selection, quotation + page for each finding, per-category status, accept/remove, CSV export.

**P1/P2:** highlighting in full text, marking a category as reviewed, flagging a question for a senior lawyer, adding a missed passage, filters, custom categories. Built only if P0 is finished and demonstrated. All of these have since been built except custom categories, including the Senior lawyer page and the `answer` column in the CSV.

**Non-goals:** legal interpretation or risk scoring, OCR for scanned PDFs, non-English contracts, drafting/redlining, multi-user accounts, processing real client contracts with a hosted model, scoring notice of non-renewal.

## Tech stack

- **Language:** Python, in the `clause_review` package in `src/`
- **Review screen:** Streamlit (>=1.40) hosts a custom component written in plain HTML, CSS and JavaScript (`src/ui/workspace.js`); Python builds the data it draws (`src/workspace_html.py`). There is no separate backend.
- **Model:** Claude Sonnet (`claude-sonnet-5-5`) via the `anthropic` Python SDK; override with `CLAUSE_MODEL`. The API key comes from an environment variable and is never stored.
- **Other model providers** (`src/clause_review/providers.py`): `mock` (offline, the code default, needs no API key; it finds clauses with keyword rules only, so its results say nothing about model quality), `local` (any model server at `CLAUSE_LOCAL_URL`, called with Python's built-in `urllib`), and `claude_code`
- **Extraction:** one model call per chunk, plus a Python `re` keyword pass for candidate sentences
- **PDF parsing:** `pypdf`
- **Storage:** SQLite (one local file), which also holds the model-response cache
- **Evaluation:** CUAD (the Contract Understanding Atticus Dataset, 510 public contracts labeled by lawyers), with an offline replay cache so results can be re-scored without an API key
- **Tests:** `pytest`

## How it's built

**Pipeline:**

1. **Ingest:** pypdf reads each page and records page starts. Unreadable or scanned files become "Failed to process".
2. **Chunk:** about 3,000-character windows with 300 characters of overlap, cut at paragraph or sentence boundaries.
3. **Extract:** one model call per chunk returns category and exact quotation as JSON. The prompt lists, for each category, what counts and what does not (worded from the approved Clause Definitions). A keyword (regex) pass is a fallback: it also finds candidate sentences, but its findings are kept only for a category the model left empty in that contract, so a model miss can still surface a candidate for review. Responses are cached by a hash of provider, model and prompt.
4. **Verify:** drop any quotation not found verbatim. Where findings in a category overlap, the model's quotation is kept over a regex one, and among quotations from the same source the tightest is kept.
5. **Store:** findings and category statuses go to SQLite.
6. **Review and export:** accept, remove or restore, then download the CSV.

Locations are PDF page numbers. A text file counts as one page. Section headings are not detected.

**Data model:** Project, Document, Finding, CategoryStatus, LLMCache (see PRD section 4d).

## Run it

You need Python 3.11 or newer (tested on 3.11, 3.12 and 3.13) and git. No API key is needed to try it: the default `mock` provider works offline.

```
git clone https://github.com/maramzv/contract-clause-reviewer.git
cd contract-clause-reviewer/src
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r ../requirements.txt     # streamlit, pypdf and anthropic (anthropic is only used with an API key)
streamlit run app.py            # opens the review screen at http://localhost:8501
```

To check the install, run `pip install pytest` and then `python -m pytest -q` (132 tests, offline, about 3 seconds).

**To use the real model instead of the mock:** copy `.env.example` (in the repository's top folder) to `.env`, set `CLAUSE_PROVIDER=anthropic` and put your key in `ANTHROPIC_API_KEY`, then run `streamlit run app.py` again. The key stays in `.env`, which git ignores.

Try it with `src/samples/sample_contract.txt`. The mock provider finds clauses with keyword rules, so its results say nothing about real model quality, and the screen says so.

**Score it against CUAD** (from `src/`; needs the CUAD files `CUADv1.json` and `test.json` from the CUAD release, which stay on your machine and are not in this repo):

```
python -m clause_review.evaluate --cuad CUADv1.json --test test.json --baseline            # regex pass only, no model, free
python -m clause_review.evaluate --cuad CUADv1.json --test test.json --limit 20 --seed 1   # uses CLAUSE_PROVIDER
```

By default it scores the 408 development contracts. The 102-contract test split is refused unless you add `--allow-test`. It was run once, on Nov 8, after the freeze (git tag `freeze-2026-11-08`); see Results below, and do not tune against it. Paid model responses are kept in `--cache`, so a rerun does not pay again.

**Settings** (copy `.env.example` to `.env`; the app, the command line and the evaluation script read it automatically, and a variable you have already exported wins over the file. It is git-ignored, so never commit a real key):

| Variable | What it does |
|---|---|
| `CLAUSE_PROVIDER` | `mock` (default), `anthropic`, `local` or `claude_code` |
| `ANTHROPIC_API_KEY` | Needed only for `anthropic` |
| `CLAUSE_MODEL` | Model name; the code defaults to `claude-sonnet-5-5` |
| `CLAUSE_WORKERS` | Parallel model calls (1 = one at a time) |
| `CLAUSE_BUDGET_USD`, `CLAUSE_PRICE_IN`, `CLAUSE_PRICE_OUT` | Spend limit. All three are needed together, and prices come from the price list. None are built in. |
| `CLAUSE_LOCAL_URL` | Address of the local model server, used when `CLAUSE_PROVIDER=local` |
| `CLAUSE_DB` | SQLite file for the review screen (default `review.db`) |

More detail, and the assumptions that are tested vs. still unmeasured, are in [src/README.md](src/README.md).

## Data and privacy

Evaluation and demos use **public contracts from CUAD** (510 contracts, 41 categories, CC BY 4.0). Real deal contracts should not be sent to a hosted model. The database stores the full text of every uploaded contract, so use public contracts only. Development uses 408 CUAD contracts. The 102-contract test split stays untouched until the answer key is frozen.

## Evaluation (after the build window)

**In short:** on the 102 held-out test contracts, one run with the frozen code scored an average F1 of 0.69, against 0.42 for a keyword-only baseline. That met the F1 target. Recall (0.74 against 0.80) and precision (0.65 against 0.70) fell short, and the reviewer pilot that would measure time saved was not run. The details follow.

| Goal | Target |
|---|---|
| Recall per category on the 102 test contracts (a match needs overlap ÷ union ≥ 0.5) | Average ≥ 0.80 |
| Precision after verification, compared against a regex-only baseline | Average ≥ 0.70, and F1 at least 10 points above baseline |
| Time saved, in a counterbalanced pilot with ≥ 2 reviewers | Median per-contract time at least 30% lower, with no more missed clauses |
| Processing time for the 30 largest test contracts (empty cache) | ≤ 30 minutes |

**How a match is counted:** a predicted passage matches a labeled one when their overlap divided by their union is at least 0.5 (Jaccard, the measure CUAD's own evaluation uses). Each labeled passage matches at most one prediction. The evaluation also prints a lenient secondary figure (overlap ÷ the shorter passage ≥ 0.5); the target above uses the Jaccard rule. Counts are pooled over contracts per category, and the headline is the average of the five categories. A contract the model fails on is counted and left out, never scored as empty.

The answer key, written category definitions and extractor prompts were frozen on Nov 8, 2026 and tagged `freeze-2026-11-08` (commit d717d6f).

**The code on `main` is newer than the frozen version.** After the freeze, the extractor prompt gained a rule ("Judge by meaning, not by keywords…", in `src/clause_review/extract.py`), so a fresh clone does not run exactly what was scored. That change has not been scored. Every result below belongs to the tag, and `git checkout freeze-2026-11-08` gives the code that produced them.

### Results on the 102 test contracts (one run, frozen code, Claude Sonnet 5.5)

Run on Nov 8 after the freeze tag was pushed, a day earlier than the schedule's Nov 9. The freeze came first, so no test result could have influenced the frozen code.

**Code changed after the tag.** The clause definitions, the keyword patterns, the verification rules (`categories.py`, `verify.py`) and the prompt text are unchanged since the tag. Since then the review screen and its store gained features (mark as reviewed, a dev model toggle, a bundled sample list, a progress screen and saved runs that can be replayed), and `extract.py` and `pipeline.py` gained optional progress callbacks that change nothing when they are off. On Nov 9 the cached 102-contract test run was replayed through the code at the tag and through the code with all of these changes: the findings are identical (same fingerprint) and the scores match the table below (precision 0.655, recall 0.738, F1 0.691). The result still belongs to the tagged version. The CSV export was also changed on Nov 10 to keep removed findings (`export.py` only; it does not touch the findings, so the scores are unaffected). Later on Nov 10 the review screen was restyled (new look, a Dev mode switch that hides the model choice and usage line, a sample-contract picker), a missing API key or package is now reported before Run for every user, one worker count is passed to the run, and a failed review now writes its traceback to the log. These changes are in `app.py`, `theme.py` and `provider_choice.py` only. They do not touch `extract.py`, `pipeline.py`, `verify.py`, `categories.py`, `export.py` or the prompts, and the findings and scores are unaffected. On Nov 10 the cached 102-contract test run was replayed once more through `developer` after these changes (no model call, no cache misses): the scores are identical (precision 0.655, recall 0.738, F1 0.691, and the same right, predicted and labeled counts in every category).

| Category | Precision | Recall | F1 | Right / predicted / labeled |
|---|---|---|---|---|
| Assignment | 0.68 | 0.67 | 0.68 | 92 / 135 / 137 |
| Change of Control | 0.44 | 0.52 | 0.47 | 32 / 73 / 62 |
| Termination for Convenience | 0.69 | 0.71 | 0.70 | 29 / 42 / 41 |
| Renewal | 0.60 | 0.84 | 0.70 | 26 / 43 / 31 |
| Governing Law | 0.86 | 0.96 | 0.91 | 86 / 100 / 90 |
| **Average of five** | **0.65** | **0.74** | **0.69** | |

Lenient secondary measure: average precision 0.69, recall 0.78, F1 0.73. No contract failed. 95% ranges for the average (resampling the 102 contracts): precision 0.57 to 0.74, recall 0.68 to 0.80, F1 0.62 to 0.76.

| Target | Result |
|---|---|
| F1 at least 10 points above the regex-only baseline | Met. Baseline F1 on the same contracts is 0.42, so the gain is about 27 points (95% range 0.21 to 0.32). The regex pass alone with its final, tighter patterns scores 0.49. |
| Average recall at least 0.80 | Not met: 0.74 (lenient 0.78). Only Renewal and Governing Law reach 0.80. |
| Average precision at least 0.70 | Not met: 0.65 (lenient 0.69); the range reaches 0.74, so a small shortfall cannot be ruled out as noise. |
| Processing time, 30 largest test contracts (empty cache) | All 102 contracts took 14 min 40 s with 4 parallel workers, so any 30 of them take less. Inferred, not timed separately. |
| Time saved in a reviewer pilot (median per-contract time at least 30% lower) | Not run: no reviewers were available. Untested. |

**Cost and speed:** the test run used 2,096 model calls and cost $8.85 (about $0.09 per contract) at $2 / $10 per million input / output tokens. A 60-contract development run cost $6.09 (about $0.10 per contract).

**How the extractor was tuned (development contracts only):** the first real-model run on 60 development contracts gave average F1 0.53. The keyword pass turned out to supply many wrong findings, so it became a backstop (0.58). The prompt then listed what counts and what does not (0.66), and the Change of Control and Renewal keyword patterns were tightened (0.71 on those 60). On 40 fresh development contracts the final code scored 0.64, so about 7 points of the gain were specific to the tuning contracts. The test split was not used for any of this.

**Read these numbers with care:**
- CUAD leaves some real clauses unlabeled and our Assignment definition is narrower than CUAD's, so precision is understated by an unknown amount.
- Change of Control is the weakest category (F1 0.47).
- The answer-key check is limited: the marks on the 10 contracts were produced with AI, not by an independent human, and 3 contracts were hand-marked by one reviewer. Ten items differed on which text counts (nine span differences and one hand mark, contract 09 Assignment). They were judged against the signed definitions on Nov 9, after the freeze and the test run, and logged in the disagreement log. Kerrian and Mara decided to keep the CUAD labels as published, so every score above uses them. As a labeled sensitivity check, removing the items the definitions would treat as ambiguous or not a clause from the answer key moves average F1 from 0.691 to 0.695 and recall from 0.738 to 0.745; precision stays at 0.655. The freeze and the test run came before these items were settled, which is not the order the evaluation plan set.
- The reviewer pilot and practitioner interviews have not been done, so the time-saved goal and the pain point are untested.
- Three correct model quotes in 60 development contracts were dropped because page-break filler sits inside the sentence; this is not fixed.

### What we would change next (not done, on purpose)

No change was made after the test run, so the frozen result stays clean. The errors below come from 100 development contracts (replayed from cached model replies), not from the test split.

- **Assignment** (development precision 0.71, recall 0.68; 41 of 128 labeled spans missed). CUAD labels sentences that make a prohibited assignment void or a breach, for example "Any purported assignment in violation of this paragraph shall be void". The model often misses them. Our "does not count" line about what happens after a transfer may be steering it away; that cause is not proven. Fix: count such sentences.
- **Termination for Convenience** (precision 0.66, recall 0.78). CUAD labels without-cause rights that end only part of the deal, such as a license, a scope of work or a fund ("We will have the right to terminate the Ad Fund by giving you thirty (30) days' advance written notice"). Our wording says "end the agreement". Fix: count a without-cause right to end part of the deal.
- **Change of Control** (precision 0.35, recall 0.53). CUAD's labels include triggers such as a party ceasing to own shares and assignment by operation of law, and the model's wrong findings include definitions and sentences such as "a change of control shall not be considered an assignment". CUAD's labeling is inconsistent here, so we expect little room to improve.
- **Verification:** a correct model quote fails the word-for-word check when page-break filler (a line of dashes, a "Source:" footer) sits inside the sentence. Fix: ignore that filler when matching.
- **Record of removed findings: done after the freeze.** It was seen in a demo run on one contract, not in the evaluation: the CSV left out a finding the reviewer removed, so it could not show that the tool proposed a passage and a person rejected it. The export now keeps removed findings as rows with the review column set to `removed`. Only `export.py` changed; the extractor, prompt, definitions and scores are untouched. The CSV format described in the PRD changed with it, and the PRD was updated.

Either definition change edits the signed Clause Definitions, so it needs approval, a new version tag, and a check on development contracts nobody has looked at. The test result would still belong to the frozen version; running a changed version on the test split again would be exploratory and should be reported that way.

## Status

**Built:** upload, category choice, findings with quotation, page and category status, the passage highlighted in the contract text, adding a passage the tool missed by selecting it in the contract, filters on the overview and export pages (all, needs review, has a question, gaps), failed files listed with the reason, accept/remove/restore, questions for a senior lawyer with answers on a Senior lawyer page, a checkbox to mark each category as reviewed (a progress mark that never changes the category's status and is not in the CSV), CSV download, the model providers with a spend limit and response cache, the CUAD loader and evaluation script (with a regex-only baseline, development split by default), and 132 passing tests (offline, on small invented files and the mock provider).

**Not built yet:** custom categories (the clause list is fixed at five). The regex-only baseline (average precision 0.48, recall 0.52, F1 0.42 on the 408 development contracts) and the real-model run on the 102 test contracts are done; results are above.

## Who did what

**Kerrian Gordon: the build and the evaluation design**
- The PRD's later updates and the scoring rule (pull requests #3 and #7).
- The Python package in `src/`: ingest, chunk, extract, verify, store, export, the model providers with a spend limit and cache, and its tests (#1).
- The Streamlit review screen, with accept, remove and restore, and the CSV download (#1, #2).
- The CUAD loader and evaluation script, with a regex-only baseline (#6).
- The written clause definitions and the answer-key design.

**Mara Munoz: research, documentation, design and the answer-key check**
- The assignment breakdown and the research: the job-description analysis and early design notes (`docs/00-assignment/`, `docs/01-research/`).
- This README and the repo setup: the `main` and `developer` branch workflow, and reviewing and merging pull requests (#1 to #7).
- The intro slideshow at `intro/` (the first version), with the project name and tagline (#4).
- The visual design and the review and Senior lawyer screens: brand files, design rounds and before/after previews are in `docs/03-design/`.
- The answer-key check: set up the test materials, read the contracts and the clause definitions, and signed off the definitions (`docs/03-tests/`). The marks for the 10 test contracts were produced by an AI model (Claude) from those contracts, not marked independently by a person, so the check is not an independent human check.

**Both:** the original PRD, owned by Kerrian and Mara together.

**Commits written by Claude Code.** As of December 9, 2026, 64 commits in this repository's history (52 on `main`) are authored as `Claude <noreply@anthropic.com>`, because that is the author Claude Code records. All 64 were made in one Claude Code session directed by Kerrian, and every pull request that carries them was opened from her GitHub account (`kerrian-gordon`): #2, #3, #6 to #16, #18, #20 to #24, #26 to #28 and #30 to #43. They include the CUAD loader and evaluation script (#6, #8 and #12), the signed definitions in the extractor prompt (#13), the results, answer-key and sources write-ups, and the README work. GitHub's contributor counts do not credit these commits to either of us, because that author is not tied to an account. `git log --author=Claude` lists them. Mara's pull requests (#4, #5, #17, #19, #25 and #29) contain no commits authored this way.

## Repo layout

```
docs/00-assignment/   the assignment breakdown
docs/01-research/     job descriptions and early design notes
docs/02-prd/          the final PRD (source of truth)
docs/03-design/       brand files, design rounds and before/after previews
docs/03-tests/        materials for the answer-key check (test contracts, marking sheet, definitions)
docs/04-presentation/ the Nov 10 results deck, kept as presented under the earlier name
docs/images/          the screenshots used in this README
intro/                the first intro slideshow (open intro/index.html); the app's own /intro page is in src/pages/
src/                  the app, the clause_review package, its pages and tests
requirements.txt      the Python packages to install
.streamlit/           the app's theme settings
```
