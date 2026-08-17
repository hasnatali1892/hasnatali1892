# Cursor prompt: persist AES-256 and Kyber PQC experiment results

Copy everything inside the block below and paste it into Cursor **in the repository that serves** `http://127.0.0.1:5173` (not a GitHub profile README repo). Keep the local Vite app running so the agent can inspect `/aes`, any Kyber/PQC pages, and the Results page.

---

```text
You are working in the local web app that is already running at http://127.0.0.1:5173.

## Goal

After experiments finish, persist the measured results against the exact algorithm configurations the user selected. This app uses two families:

1. Symmetric AES-256 modes on `/aes`
2. Kyber post-quantum KEM parameter sets (PQC)

Results must be stored per selected algorithm (never as one unlabeled blob) and must appear in the existing Results section. AES rows and Kyber rows live in the same results store, but they must remain comparable only within a family unless the UI already defines a hybrid experiment.

## What to inspect first

1. Open `/aes`, the Results route/page, and every Kyber/PQC route. Likely paths include `/kyber`, `/pqc`, `/kem`, `/ml-kem`, or a Kyber selector on the same experiment UI as AES. Discover the real routes, labels, and “Select all” controls from the running app. Do not assume a path if the UI uses a different one.
2. Identify how experiments currently run, what metrics they already produce, and whether any persistence already exists (localStorage, IndexedDB, file export, backend API, in-memory store).
3. Reuse the existing experiment runner, metric names, and Results UI patterns. Do not invent a second experiment engine.
4. If persistence does not exist yet, add a small durable store (prefer whatever the app already uses; otherwise `localStorage` keyed by experiment type is enough unless a backend already exists).

## AES-256 configurations that must be supported

On `/aes`, under **Symmetric cipher (AES-256)**, the user can select all of these modes. Treat this list as the canonical AES set:

1. AES-256-GCM
2. AES-256-OCB
3. AES-256-CCM
4. AES-256-CBC
5. AES-256-CTR

AES requirements:

- If the user clicks **Select all** on AES, run and save a result row for every AES mode above.
- If the user selects a subset, save only the selected modes.
- Never collapse all modes into a single unlabeled “AES-256” result. Each saved record must include the exact mode string (for example `AES-256-GCM`).
- Keep other AES page settings that were used for the run (payload size, iterations, key/IV handling, associated data, padding, etc.) attached to the same record.

## Kyber PQC configurations that must be supported

The user also ran experiments with different Kyber PQC algorithms. Treat Kyber as a separate algorithm family (`KYBER` / `ML-KEM`). Discover the exact labels from the UI, including any “Select all” control.

Canonical Kyber parameter sets to support if present (use the app’s real names if they differ, and keep both Kyber and ML-KEM aliases if the UI shows them):

1. Kyber512 / ML-KEM-512
2. Kyber768 / ML-KEM-768
3. Kyber1024 / ML-KEM-1024

Also persist any extra Kyber variants the UI actually exposes, for example:

- Kyber512-90s, Kyber768-90s, Kyber1024-90s
- Compressed vs uncompressed keys if the UI distinguishes them
- Any hybrid Kyber+AES or Kyber+X25519 option

Kyber requirements:

- If the user clicks **Select all** on Kyber, run and save a result row for every selected Kyber parameter set.
- If the user selects a subset (for example only Kyber768 and Kyber1024), save only those.
- Never collapse Kyber into a single unlabeled “PQC” or “Kyber” result. Each saved record must include the exact parameter-set string (for example `Kyber768` or `ML-KEM-768`).
- Keep Kyber page settings attached to the record: parameter set, security level, iteration count, payload/shared-secret size, RNG settings, hybrid wrapping, etc.
- Kyber is a KEM, not a symmetric cipher. Save KEM metrics (keygen / encapsulate / decapsulate, key and ciphertext sizes). Do not force Kyber into AES encrypt/decrypt columns.

## Shared save rules

- After an experiment finishes, save automatically. A visible “Results saved” confirmation is fine.
- Saving must happen only after the experiment actually completes (or fails) for that algorithm.
- If an algorithm is unsupported in the current runtime, still save a record with `status: unsupported` and the reason. Do not silently skip it.
- Add a “View in Results” control on the experiment page that opens Results filtered to that `runId`.
- AES Select-all and Kyber Select-all are separate batches unless the UI has a single combined run. Use one `runId` per batch. If the user explicitly runs a hybrid AES+Kyber experiment, one `runId` may contain both families; tag each record with its family.

## Data model

Use one results store for both families. Each completed algorithm produces one record similar to:

Shared fields:

- `id`: unique id
- `createdAt`: ISO timestamp
- `runId`: shared id for one Select-all / one experiment batch
- `family`: `AES-256` | `KYBER`
- `algorithm`: exact UI label (`AES-256-GCM`, `Kyber768`, `ML-KEM-1024`, …)
- `config`: snapshot of the form at run time
- `status`: `success` | `failed` | `unsupported`
- `error`: optional reason

AES-only fields (`family = AES-256`):

- `mode`: `AES-256-GCM` | `AES-256-OCB` | `AES-256-CCM` | `AES-256-CBC` | `AES-256-CTR`
- `authenticated`: true for GCM/OCB/CCM, false for CBC/CTR
- `metrics`: encrypt time, decrypt time, throughput MB/s, ciphertext size, tag/overhead, success/fail

Kyber-only fields (`family = KYBER`):

- `parameterSet`: `Kyber512` | `Kyber768` | `Kyber1024` (or ML-KEM / 90s names from the UI)
- `securityLevel`: 1 | 3 | 5 when known (512 → 1, 768 → 3, 1024 → 5)
- `nistName`: `ML-KEM-512` | `ML-KEM-768` | `ML-KEM-1024` when mappable
- `metrics`: key generation time, encapsulation time, decapsulation time, public key size, secret key size, ciphertext size, shared secret size, iterations, throughput if the runner already reports it

When several AES modes or several Kyber sets are selected, create one `runId` and one record per algorithm. Do not overwrite a previous algorithm’s numbers; append a new run.

## How the Results section must reflect these records

Results must show AES and Kyber as two first-class families in one page, not only AES.

### 1. Family switch / overview

Top of Results:

- Summary counts: AES-256 runs vs Kyber PQC runs, latest timestamp for each
- Filter: family = All | AES-256 | Kyber
- Filter: status, date, latest run
- AES mode filter: GCM / OCB / CCM / CBC / CTR
- Kyber parameter-set filter: Kyber512 / Kyber768 / Kyber1024 (plus any extra variants found in the UI)

Default view: latest run from each family, or the newest run overall with a family badge.

### 2. AES-256 summary table

One row per AES mode for the selected AES run:

| Mode | Auth | Encrypt time | Decrypt time | Throughput | Overhead / tag | Status |
|---|---|---|---|---|---|---|
| AES-256-GCM | Yes | … | … | … | … | success |
| AES-256-OCB | Yes | … | … | … | … | success |
| AES-256-CCM | Yes | … | … | … | … | success |
| AES-256-CBC | No | … | … | … | n/a or padding | success |
| AES-256-CTR | No | … | … | … | n/a | success |

Group by `runId` as “AES-256 (5 modes)” for Select-all.

### 3. Kyber PQC summary table

One row per Kyber parameter set for the selected Kyber run. Do not reuse AES encrypt/decrypt headers.

| Parameter set | NIST name | Security level | Keygen | Encapsulate | Decapsulate | Public key | Secret key | Ciphertext | Status |
|---|---|---|---|---|---|---|---|---|---|
| Kyber512 | ML-KEM-512 | 1 | … | … | … | … | … | … | success |
| Kyber768 | ML-KEM-768 | 3 | … | … | … | … | … | … | success |
| Kyber1024 | ML-KEM-1024 | 5 | … | … | … | … | … | … | success |

Group by `runId` as “Kyber PQC (N parameter sets)” for Select-all.

If the UI also ran 90s or hybrid Kyber variants, add rows for those instead of dropping them.

### 4. Do not mix incomparable metrics in one unlabeled table

AES throughput and Kyber encapsulate time are different primitives. Results may show them on the same page, in two sections or two tabs, but:

- Do not put Kyber512 in the AES mode table.
- Do not put AES-256-GCM in the Kyber parameter-set table.
- A combined dashboard is allowed only with a clear family column and metric columns that are empty/N/A when they do not apply.
- If the product already has a hybrid story (Kyber encapsulates an AES key, then AES encrypts the payload), show that as a hybrid run: Kyber KEM metrics plus AES bulk-encryption metrics, linked by the same `runId`.

### 5. Charts

Preferred:

- AES bar chart: encrypt/decrypt time or throughput, one bar per AES mode
- Kyber bar chart: keygen / encaps / decaps time, one bar per parameter set
- Optional Kyber size chart: public key / secret key / ciphertext bytes vs security level

### 6. Detail panel

Clicking a row opens the full config snapshot plus raw metrics, including family, exact algorithm label, and the page that produced it (`/aes` or the Kyber route).

### 7. History

Keep previous AES and Kyber runs. Default to latest. History must be filterable by family so Kyber results are not buried under AES or vice versa.

### 8. Empty and partial states

- No AES results yet: prompt the user to run `/aes` with one or more AES-256 modes.
- No Kyber results yet: prompt the user to run the Kyber/PQC page with one or more parameter sets.
- Partial Select-all: if some algorithms succeeded and one is unsupported, still render every selected row and highlight the failure.

## Implementation constraints

- Match existing visual style, routing, and state management.
- Do not break other cipher/experiment types if they already save results.
- Keep types strict; avoid `any` if the project is TypeScript.
- Add or update tests for:
  - AES Select-all creating five records with one `runId`
  - Kyber Select-all creating one record per parameter set with one `runId`
  - Results rendering AES and Kyber in separate comparable tables
  - Filters by family, AES mode, and Kyber parameter set
- After implementing, verify in the browser:
  1. On `/aes`, select all five AES-256 modes, run, confirm five AES records are saved
  2. On the Kyber/PQC page, select all available Kyber types, run, confirm one record per Kyber parameter set is saved
  3. Open Results and confirm both families appear: AES comparison table and Kyber comparison table
  4. Confirm a Kyber512 result cannot be mistaken for an AES mode row

## Out of scope

- Do not change cryptographic implementations unless saving/results wiring requires a small adapter.
- Do not remove any existing AES mode or Kyber parameter set from the selectors.
- Do not “normalize” Kyber into fake encrypt/decrypt numbers to make it look like AES.
```

---

## How AES and Kyber results should appear in the Results section

Use this as the product intent behind the prompt.

**Two families, one Results page.** AES-256 is a symmetric cipher. Kyber is a post-quantum KEM. Both must be saved and shown, but not as if they were the same algorithm.

**AES Select-all → five comparable rows.** AES-256-GCM, AES-256-OCB, AES-256-CCM, AES-256-CBC, AES-256-CTR. GCM/OCB/CCM are authenticated; CBC/CTR are not.

**Kyber Select-all → one row per parameter set.** Typical set is Kyber512, Kyber768, Kyber1024 (ML-KEM-512/768/1024), plus any extra variants the UI actually ran. Columns are keygen, encapsulate, decapsulate, and key/ciphertext sizes, not AES encrypt/decrypt.

**Higher Kyber level costs more.** Results should make the tradeoff obvious: Kyber1024 is stronger (security level 5) and usually slower with larger keys than Kyber512 (level 1). That is the PQC analogue of comparing AES modes.

**Hybrid runs stay linked.** If an experiment uses Kyber to wrap an AES-256 session key, one `runId` can hold Kyber KEM metrics and AES bulk metrics together, with a hybrid badge. Otherwise keep batches separate.

**Failures stay visible.** Unsupported OCB, CCM, or a missing Kyber variant still appears as `unsupported`.

**Closed-loop navigation.** Experiment pages save on completion and jump to Results filtered by `runId`. Results can return to `/aes` or the Kyber page with the same selection restored when that is easy.

Suggested layout:

1. Overview: latest AES run + latest Kyber run
2. Filters: family, AES modes, Kyber parameter sets, status, date
3. AES run card and comparison table/chart
4. Kyber run card and comparison table/chart
5. Per-algorithm detail (full metrics + config snapshot)

Reflection path:

- AES: config on `/aes` → one saved record per mode → Results AES table
- Kyber: config on the PQC/Kyber page → one saved record per parameter set → Results Kyber table
- Same Results store, two honest comparison views
