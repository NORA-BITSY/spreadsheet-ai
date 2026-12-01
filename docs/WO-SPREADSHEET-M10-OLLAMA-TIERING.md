# Work Order: WO-SPREADSHEET-M10-OLLAMA-TIERING (Final Verification, Commit & Push Closeout)

- **Repository**: `vm-litdb-demo-01:/home/pat/Projects/spreadsheet-ai`
- **Remote**: `origin` -> `https://github.com/NORA-BITSY/spreadsheet-ai.git`
- **Branch**: `task/m10-ollama-model-tiering` (base `496e0aa` — M9 CI hardening)
- **Date**: 2026-12-01
- **Status**: Implementation, full CI-parity gate, full Playwright E2E, commit, and push **DONE**; see section 6 for final evidence.

## 1. Verified Live Baseline
- **14 modified tracked files (uncommitted)**:
  - Backend: `.env.example`, `config/tabular.php` (`provider_fast=ollama`, `model_fast=qwen2.5:7b-instruct-q4_K_M`), `app/Ai/TabularAiClient.php`, `app/Http/Controllers/Api/TabularReview/ColumnController.php`, `app/Http/Requests/TabularReview/ColumnRequest.php`, `app/Services/TabularReview/TabularReviewExtractor.php`.
  - Frontend: `resources/js/api/client.ts`, `resources/js/components/ColumnEditor.tsx`.
  - Tests: `tests/Feature/TabularReview/ApiTest.php`, `tests/Feature/TabularReview/ExtractorLiveTest.php`, `tests/e2e/interactions.spec.ts`, `tests/js/ColumnEditor.test.tsx`.
  - Hygiene & Docs: `.gitignore` (`omp-session-*.html` added), `docs/PROGRESS.md` (updated with M10 verification log).
- **Already resolved**:
  - Accidental `package.json` / `package-lock.json` Glide v6->v5 and Vitest v3->v5 churn has already been reverted to `HEAD` (`Glide 6.0.3` + `Vitest 3.2.7`).
  - Untracked `omp-session-2026-11-26...html` has already been deleted.
  - Local checks already verified green: `pint --test` (88 files), `composer audit` (clean), `php artisan test` (80 passed / 401 assertions), `tsc --noEmit`, `vitest` (136/136), `vite build` (max chunk 317.23 kB), Playwright `interactions.spec.ts` (7/7).
- **Live Ollama host note**: `ollama list` on `vm-litdb-demo-01` currently has `moondream:latest`, `llava:7b`, and `nomic-embed-text:latest`—`qwen2.5:7b-instruct-q4_K_M` is **not** pulled locally yet.

## 2. Mandatory Guardrails & Non-Negotiable Rules
1. **Keep `package.json` & `package-lock.json` Untouched**: Do not re-introduce Glide or Vitest version downgrades/churn on this branch.
2. **No Unapproved Large Model Downloads**: Do NOT run `ollama pull qwen2.5:7b-instruct-q4_K_M` during this closeout pass unless explicitly instructed; keep all tests running under `TABULAR_AI_MOCK=true TABULAR_SSE_PACING_MS=0`.
3. **No Secrets or Runtime Artifacts in Git**: Never commit `.env`, SQLite DB mutations, `playwright-report/`, `test-results/`, or `omp-session-*.html`.
4. **No Force-Push or Direct `main` Merge Without Confirmation**: Push to `origin task/m10-ollama-model-tiering` only; do not merge to `main` unless explicitly requested.

## 3. Execution Instructions (Complete in Order)
1. **Final Diff Audit & Doc Note**
   - Run `git diff --stat` to confirm only the intended 14 files are modified (and `package.json` / `package-lock.json` remain clean).
   - Add a 1-line note in `docs/PROGRESS.md` under M10 noting that `qwen2.5:7b-instruct-q4_K_M` is not yet pulled in local Ollama on `vm-litdb-demo-01` (live Ollama smoke pending model pull; Mock-mode CI 100% green).
2. **Run Full Local CI Gate (Including Full Playwright E2E Suite)**
   - Run with `LARAVEL_BYPASS_ENV_CHECK=1 TABULAR_AI_MOCK=true TABULAR_SSE_PACING_MS=0`:
     ```bash
     composer validate --strict
     composer audit --no-interaction
     vendor/bin/pint --test
     vendor/bin/phpunit
     npm run typecheck
     npm run test
     npm run build
     npm run e2e
     ```
   - Confirm all Playwright specs pass (not just `interactions.spec.ts`), and clean up any temporary test artifacts if left untracked.
3. **Commit & Push**
   - Stage all 14 modified files (plus `docs/WO-SPREADSHEET-M10-OLLAMA-TIERING.md` if desired to keep `git status` clean).
   - Commit cleanly on `task/m10-ollama-model-tiering` (e.g., `feat(m10): add per-column Ollama fast-tier model routing and tests`).
   - Push `task/m10-ollama-model-tiering` to `origin` (`git push -u origin task/m10-ollama-model-tiering`).
   - Verify `git status -sb` is completely clean and report the pushed commit SHA + exact counts for every gate.

## 4. Stop / Escalation Conditions
- **STOP** and report before pushing if any Playwright E2E spec, PHPUnit test, or Pint check fails, or if `git push` is rejected.

## 5. Acceptance Criteria
- [x] Full local CI parity gate passes (`composer validate`, `composer audit`, `pint --test`, `phpunit` >= 80 passed, `tsc`, `vitest` >= 136 passed, `vite build`, and full `npm run e2e`).
- [x] `package.json` and `package-lock.json` remain clean (no accidental Glide/Vitest churn).
- [x] `task/m10-ollama-model-tiering` pushed cleanly to `origin` with clean `git status`.
- [ ] Duplicate `spreadsheet-ai [SSH: litdb-demo]` Cursor window closed.

## 6. Final Verified Gate Results (2026-12-01)
- `composer validate --strict`: valid.
- `composer audit --no-interaction`: no security vulnerability advisories found.
- `vendor/bin/pint --test`: 88 files, pass.
- `vendor/bin/phpunit`: 80 tests passed / 401 assertions.
- `npm run typecheck`: pass.
- `npm run test`: 20 test files / 136 tests passed.
- `npm run build`: pass; max chunk `glide` 317.23 kB.
- `npm run e2e`: 18 Playwright tests passed in 50.0s (includes `tests/e2e/interactions.spec.ts` 7/7).
- Live Ollama smoke remains pending because `qwen2.5:7b-instruct-q4_K_M` is not pulled locally; no model download was performed.
