# Cursor prompt: persist AES-256 experiment results by cipher mode

Copy everything inside the block below and paste it into Cursor **in the repository that serves** `http://127.0.0.1:5173/aes` (not a GitHub profile README repo). Keep the local Vite app running so the agent can inspect `/aes` and the Results page.

---

```text
You are working in the local web app that is already running at http://127.0.0.1:5173.

## Goal

After AES experiments finish on `/aes`, persist the measured results against the AES-256 configurations the user selected. Results must be stored per cipher mode and must appear in the existing Results section (do not leave them only as a one-off on-screen dump).

## AES configurations that must be supported

On `/aes`, under **Symmetric cipher (AES-256)**, the user can select all of these modes. Treat this list as the canonical set:

1. AES-256-GCM
2. AES-256-OCB
3. AES-256-CCM
4. AES-256-CBC
5. AES-256-CTR

Requirements:

- If the user clicks **Select all**, run and save a result row for every mode above.
- If the user selects a subset, save only the selected modes.
- Never collapse all modes into a single unlabeled “AES-256” result. Each saved record must include the exact mode string (for example `AES-256-GCM`).
- Keep other AES page settings that were used for the run (payload size, iterations, key/IV handling, authenticated vs unauthenticated notes, etc.) attached to the same record so results stay comparable.

## What to inspect first

1. Open `/aes` and the Results route/page. Identify how experiments currently run, what metrics they already produce, and whether any persistence already exists (localStorage, IndexedDB, file export, backend API, in-memory store).
2. Reuse the existing experiment runner, metric names, and Results UI patterns. Do not invent a second experiment engine.
3. If persistence does not exist yet, add a small durable store (prefer whatever the app already uses; otherwise `localStorage` keyed by experiment type is enough unless a backend already exists).

## Data model for a saved AES result

Each completed experiment for one cipher must produce one record similar to:

- `id`: unique id
- `createdAt`: ISO timestamp
- `algorithmFamily`: `AES-256`
- `mode`: one of `AES-256-GCM` | `AES-256-OCB` | `AES-256-CCM` | `AES-256-CBC` | `AES-256-CTR`
- `authenticated`: true for GCM/OCB/CCM, false for CBC/CTR
- `config`: snapshot of the `/aes` form at run time (selected modes, payload size, iteration count, associated data if any, padding, etc.)
- `metrics`: whatever the experiment already measures (encrypt time, decrypt time, throughput MB/s, ciphertext size, tag/overhead, success/fail, error message)
- `status`: `success` | `failed` | `unsupported`
- `runId`: shared id so a “Select all” batch of five modes can be grouped as one experiment run

When several modes are selected, create one `runId` and one record per mode. Do not overwrite a previous mode’s numbers; append a new run.

## Behavior on `/aes`

- After the experiment finishes, save automatically. Do not require a hidden extra step; a visible “Results saved” confirmation is fine.
- Saving must happen only after the experiment actually completes (or fails) for that mode.
- If a mode is unsupported in the current runtime, still save a record with `status: unsupported` and the reason, so the Results section can show the gap instead of silently skipping it.
- Keep the current experiment UI working. Add a short link/button such as “View in Results” that goes to the Results page filtered to this run.

## How the Results section must reflect these records

Update the Results section so AES-256 runs are visible, comparable, and filterable. Implement all of the following:

### 1. AES-256 summary table (primary view)

Show one row per mode for the latest run (or a selected run), with columns such as:

| Mode | Auth | Encrypt time | Decrypt time | Throughput | Overhead / tag | Status |
|---|---|---|---|---|---|---|
| AES-256-GCM | Yes | … | … | … | … | success |
| AES-256-OCB | Yes | … | … | … | … | success |
| AES-256-CCM | Yes | … | … | … | … | success |
| AES-256-CBC | No | … | … | … | n/a or padding | success |
| AES-256-CTR | No | … | … | … | n/a | success |

If a mode was not selected in that run, show it as “not run” rather than omitting it when the user is looking at a Select-all comparison. For filtered subset runs, only show selected modes.

### 2. Grouping

- Group by `runId` so a Select-all experiment appears as one card/section titled with the timestamp and “AES-256 (5 modes)”.
- Inside the group, list the five modes so the user can compare GCM vs OCB vs CCM vs CBC vs CTR at a glance.

### 3. Filters and comparison

Add Results filters:

- Algorithm family: AES-256
- Mode: GCM / OCB / CCM / CBC / CTR (multi-select)
- Authenticated vs unauthenticated
- Status: success / failed / unsupported
- Date / latest run

Optional but preferred: a comparison chart (bar chart) of encrypt/decrypt time or throughput with one bar per mode for the selected run.

### 4. Detail panel

Clicking a row opens the full config snapshot plus raw metrics, so the user can see exactly which `/aes` settings produced those numbers.

### 5. History

Keep previous runs. The Results page should not show only the last experiment. Provide latest-run default view plus a history list.

### 6. Empty and partial states

- No AES results yet: explain that the user should run experiments on `/aes` with one or more AES-256 modes selected.
- Partial Select-all: if 4/5 modes succeeded and one is unsupported, still render all five rows and highlight the failure.

## Implementation constraints

- Match existing visual style, routing, and state management.
- Do not break other cipher/experiment types if they already save results.
- Keep types strict; avoid `any` if the project is TypeScript.
- Add or update tests around save/load, Select-all creating five records with one `runId`, and Results rendering those five modes.
- After implementing, verify against http://127.0.0.1:5173/aes:
  1. Select all five AES-256 modes
  2. Run the experiment
  3. Confirm five records are saved
  4. Open Results and confirm the comparison table/chart shows GCM, OCB, CCM, CBC, and CTR for that run

## Out of scope

- Do not change the cryptographic implementations unless saving/results wiring requires a small adapter.
- Do not remove any existing AES mode from the `/aes` selector.
```

---

## How these results should appear in the Results section

Use this as the product intent behind the prompt.

**One experiment run, five comparable rows.** When the user selects all AES-256 modes on `/aes`, Results should not show a single AES score. It should show a grouped run: AES-256-GCM, AES-256-OCB, AES-256-CCM, AES-256-CBC, and AES-256-CTR side by side.

**Authenticated vs stream/block modes stay distinct.** GCM, OCB, and CCM are authenticated (AEAD) and will typically include tag/overhead metrics. CBC and CTR are not AEAD; Results should label that clearly so faster CTR/CBC numbers are not mistaken for equivalent security.

**Latest run first, history retained.** The default Results view is the newest `/aes` run. Older runs remain available so configuration changes (payload size, iterations, and so on) can be compared later.

**Failures are first-class.** If the browser/runtime cannot run OCB or CCM, Results still lists that mode as `unsupported` instead of hiding it. That makes Select-all experiments honest.

**Navigation is closed-loop.** `/aes` saves automatically when the experiment finishes and offers a way to jump to Results filtered to that `runId`. Results can link back to `/aes` with the same mode selection restored when that is easy to do.

Suggested layout:

1. Filters: family = AES-256, modes, status, date
2. Run card: timestamp, shared config snapshot, “5 modes”
3. Comparison table of the five modes
4. Optional bar chart of throughput or latency
5. Per-mode detail (full metrics + config)

That is the reflection path: **config selected on `/aes` → experiment runs per mode → one saved record per mode → Results groups them by run and displays a five-mode comparison.**
