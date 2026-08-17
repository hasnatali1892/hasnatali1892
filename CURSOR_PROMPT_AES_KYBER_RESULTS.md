# Cursor prompt: persist AES-256 and Kyber PQC experiment results

Copy everything inside the block below and paste it into Cursor **in the repository that serves** `http://127.0.0.1:5173` (not a GitHub profile README repo). Keep the local Vite app running so the agent can inspect `/aes`, every Kyber/PQC page, and the Results page.

This version covers **both families the user actually ran**:

- Symmetric AES-256 modes
- Different Kyber PQC (ML-KEM) algorithm types

---

```text
You are working in the local web app that is already running at http://127.0.0.1:5173.

## Goal

The user ran experiments with TWO algorithm families, not AES alone:

1. Symmetric cipher AES-256 modes on `/aes`
2. Different Kyber post-quantum KEM types (PQC / ML-KEM) on the Kyber page(s)

After each experiment finishes, persist the measured results against the exact algorithm(s) selected. Results must be stored per selected algorithm and must appear in the existing Results section.

Do not treat this as an AES-only feature. Kyber PQC types are first-class and must be saved and shown with the same care as AES-256-GCM / OCB / CCM / CBC / CTR.

AES rows and Kyber rows live in the same results store. Compare AES only to AES, and Kyber only to Kyber, unless the UI already defines a hybrid Kyber+AES experiment.

## What to inspect first

1. Open `/aes`, the Results route/page, and every Kyber/PQC route. Likely paths include `/kyber`, `/pqc`, `/kem`, `/ml-kem`, `/crystals-kyber`, or a Kyber selector on the same experiment UI as AES. Discover the real routes, labels, checkboxes, and “Select all” controls from the running app. Do not hard-code a path if the UI uses a different one.
2. On the Kyber UI, list every selectable Kyber type the app actually offers. The user said they used different types of Kyber PQC algorithms — persist whatever the selector shows, not a guessed subset.
3. Identify how experiments currently run, what metrics they already produce, and whether any persistence already exists (localStorage, IndexedDB, file export, backend API, in-memory store).
4. Reuse the existing experiment runner, metric names, and Results UI patterns. Do not invent a second experiment engine.
5. If persistence does not exist yet, add a small durable store (prefer whatever the app already uses; otherwise `localStorage` keyed by experiment type is enough unless a backend already exists).

## Family A — AES-256 configurations that must be supported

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

## Family B — Kyber PQC algorithm types that must be supported

The user used different types of Kyber PQC algorithms in addition to AES. Treat Kyber as a separate algorithm family (`KYBER` / `ML-KEM`). Discover the exact labels from the UI, including any **Select all** control, and persist every type that was selected.

Canonical Kyber types to support if present (use the app’s real names if they differ; keep both CRYSTALS-Kyber and NIST ML-KEM names if the UI shows either):

Standard CRYSTALS-Kyber / FIPS 203 ML-KEM:

1. Kyber512 / ML-KEM-512   (NIST security category 1)
2. Kyber768 / ML-KEM-768   (NIST security category 3)
3. Kyber1024 / ML-KEM-1024 (NIST security category 5)

Additional Kyber types — persist these too when the UI exposes them, because the user said they used different Kyber types, not only one parameter set:

- Kyber512-90s, Kyber768-90s, Kyber1024-90s (AES-NI / SHA2 “90s” variants)
- Round-2 vs Round-3 vs FIPS 203 names if the selector distinguishes them
- Implementation variants if shown (ref, avx2, aarch64, clean, liboqs, wasm, js)
- Compressed vs uncompressed keys if the UI distinguishes them
- Hybrid options if shown, for example:
  - Kyber + AES-256-GCM (KEM wraps an AES session key, AES encrypts the payload)
  - Kyber + AES-256-CTR / CBC / OCB / CCM
  - Kyber768 + X25519 / X-Wing / other classical+PQC hybrids

Kyber requirements:

- If the user clicks **Select all** on Kyber, run and save a result row for every selected Kyber type.
- If the user selects a subset (for example only Kyber768 and Kyber1024), save only those.
- Never collapse Kyber into a single unlabeled “PQC” or “Kyber” result. Each saved record must include the exact type string from the UI (for example `Kyber768`, `ML-KEM-1024`, or `Kyber512-90s`).
- Keep Kyber page settings attached to the record: parameter set, security level, 90s vs standard, implementation variant, iteration count, payload/shared-secret size, RNG settings, hybrid wrapping cipher, etc.
- Kyber is a KEM, not a symmetric cipher. Save KEM metrics (keygen / encapsulate / decapsulate, public key / secret key / ciphertext / shared-secret sizes). Do not force Kyber into AES encrypt/decrypt columns.
- If a Kyber type is paired with AES in the same experiment, save both sides (see Hybrid runs).

## Shared save rules

- After an experiment finishes, save automatically. A visible “Results saved” confirmation is fine.
- Saving must happen only after the experiment actually completes (or fails) for that algorithm.
- If an algorithm is unsupported in the current runtime, still save a record with `status: unsupported` and the reason. Do not silently skip it.
- Add a “View in Results” control on the experiment page that opens Results filtered to that `runId`.
- AES Select-all and Kyber Select-all are separate batches unless the UI has a single combined run. Use one `runId` per batch.
- If the user explicitly runs a hybrid AES+Kyber experiment, one `runId` may contain both families; tag each record with its family and a `hybrid: true` flag.

## Data model

Use one results store for both families. Each completed algorithm produces one record similar to:

Shared fields:

- `id`: unique id
- `createdAt`: ISO timestamp
- `runId`: shared id for one Select-all / one experiment batch
- `family`: `AES-256` | `KYBER` | `HYBRID`
- `algorithm`: exact UI label (`AES-256-GCM`, `Kyber768`, `ML-KEM-1024`, `Kyber512-90s`, …)
- `config`: snapshot of the form at run time
- `status`: `success` | `failed` | `unsupported`
- `error`: optional reason
- `sourcePath`: `/aes` or the Kyber route that produced the record

AES-only fields (`family = AES-256`):

- `mode`: `AES-256-GCM` | `AES-256-OCB` | `AES-256-CCM` | `AES-256-CBC` | `AES-256-CTR`
- `authenticated`: true for GCM/OCB/CCM, false for CBC/CTR
- `metrics`: encrypt time, decrypt time, throughput MB/s, ciphertext size, tag/overhead

Kyber-only fields (`family = KYBER`):

- `parameterSet`: exact type from the UI (`Kyber512`, `Kyber768`, `Kyber1024`, `Kyber512-90s`, `ML-KEM-768`, …)
- `kyberVariant`: `standard` | `90s` | `ml-kem` | other label the UI uses
- `securityLevel`: 1 | 3 | 5 when known (512 → 1, 768 → 3, 1024 → 5)
- `nistName`: `ML-KEM-512` | `ML-KEM-768` | `ML-KEM-1024` when mappable
- `implementation`: ref / avx2 / wasm / etc. when the UI shows it
- `metrics`: key generation time, encapsulation time, decapsulation time, public key size, secret key size, ciphertext size, shared secret size, iterations, throughput if the runner already reports it

Hybrid fields (`family = HYBRID`, only if the UI actually runs Kyber+AES together):

- `kemAlgorithm`: the Kyber type used
- `symmetricAlgorithm`: the AES-256 mode used
- `metrics`: Kyber KEM metrics plus AES bulk encrypt/decrypt metrics in nested objects, not flattened into one ambiguous time field

When several AES modes or several Kyber types are selected, create one `runId` and one record per algorithm. Do not overwrite a previous algorithm’s numbers; append a new run.

## How the Results section must reflect these records

Results must show AES-256 and Kyber PQC as two first-class families on one page. The previous AES-only Results view is not enough.

### 1. Family switch / overview

Top of Results:

- Summary counts: AES-256 runs vs Kyber PQC runs vs hybrid runs, latest timestamp for each
- Filter: family = All | AES-256 | Kyber | Hybrid
- Filter: status, date, latest run
- AES mode filter: GCM / OCB / CCM / CBC / CTR
- Kyber type filter: every Kyber type discovered in the UI (Kyber512 / Kyber768 / Kyber1024, 90s, ML-KEM names, hybrids)

Default view: latest run from each family, or the newest run overall with a family badge (`AES-256` or `Kyber PQC`).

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

One row per Kyber type for the selected Kyber run. Do not reuse AES encrypt/decrypt headers.

| Kyber type | NIST name | Variant | Security level | Keygen | Encapsulate | Decapsulate | Public key | Secret key | Ciphertext | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| Kyber512 | ML-KEM-512 | standard | 1 | … | … | … | … | … | … | success |
| Kyber768 | ML-KEM-768 | standard | 3 | … | … | … | … | … | … | success |
| Kyber1024 | ML-KEM-1024 | standard | 5 | … | … | … | … | … | … | success |
| Kyber512-90s | ML-KEM-512 | 90s | 1 | … | … | … | … | … | … | success |

Group by `runId` as “Kyber PQC (N types)” for Select-all.

Render a row for every Kyber type that was actually selected in that run. If the UI offered six types and the user selected all six, Results must show six rows, not a collapsed “Kyber” score.

### 4. Hybrid AES + Kyber (only if the app ran this)

If an experiment uses Kyber to establish a shared secret and AES-256 to encrypt the payload, show one hybrid run card with two linked blocks:

- Kyber block: type (for example Kyber768), keygen / encaps / decaps, sizes
- AES block: mode (for example AES-256-GCM), encrypt / decrypt / throughput

Same `runId`, hybrid badge, so the user can see which Kyber type was paired with which AES mode.

### 5. Do not mix incomparable metrics in one unlabeled table

AES throughput and Kyber encapsulate time are different primitives. Results may show them on the same page, in two sections or two tabs, but:

- Do not put Kyber512 in the AES mode table.
- Do not put AES-256-GCM in the Kyber type table.
- A combined dashboard is allowed only with a clear family column and metric columns that are empty/N/A when they do not apply.
- Do not rank “Kyber768 vs AES-256-GCM” as if they were interchangeable ciphers unless the product already has an explicit hybrid comparison.

### 6. Charts

Preferred:

- AES bar chart: encrypt/decrypt time or throughput, one bar per AES mode
- Kyber bar chart: keygen / encaps / decaps time, one bar per Kyber type
- Optional Kyber size chart: public key / secret key / ciphertext bytes vs security level (512 vs 768 vs 1024)
- Optional hybrid chart: KEM time vs AES bulk time for the same payload

### 7. Detail panel

Clicking a row opens the full config snapshot plus raw metrics, including family, exact algorithm label, Kyber variant if any, and the page that produced it (`/aes` or the Kyber route).

### 8. History

Keep previous AES and Kyber runs. Default to latest. History must be filterable by family so Kyber results are not buried under AES or vice versa.

### 9. Empty and partial states

- No AES results yet: prompt the user to run `/aes` with one or more AES-256 modes.
- No Kyber results yet: prompt the user to run the Kyber/PQC page with one or more Kyber types.
- Partial Select-all: if some algorithms succeeded and one is unsupported, still render every selected row and highlight the failure.

## Implementation constraints

- Match existing visual style, routing, and state management.
- Do not break other cipher/experiment types if they already save results.
- Keep types strict; avoid `any` if the project is TypeScript.
- Add or update tests for:
  - AES Select-all creating five records with one `runId`
  - Kyber Select-all creating one record per Kyber type with one `runId`
  - Distinct records for Kyber512 vs Kyber768 vs Kyber1024 (and 90s / ML-KEM names if present)
  - Results rendering AES and Kyber in separate comparable tables
  - Filters by family, AES mode, and Kyber type
  - Hybrid run linking a Kyber type to an AES mode when that experiment exists
- After implementing, verify in the browser:
  1. On `/aes`, select all five AES-256 modes, run, confirm five AES records are saved
  2. On the Kyber/PQC page, select all available Kyber types, run, confirm one record per Kyber type is saved
  3. Open Results and confirm both families appear: AES comparison table and Kyber comparison table
  4. Confirm Kyber512 / Kyber768 / Kyber1024 are separate rows, not one “Kyber” row
  5. Confirm a Kyber result cannot be mistaken for an AES mode row
  6. If a hybrid Kyber+AES experiment exists, confirm both sides show under one `runId`

## Out of scope

- Do not change cryptographic implementations unless saving/results wiring requires a small adapter.
- Do not remove any existing AES mode or Kyber type from the selectors.
- Do not “normalize” Kyber into fake encrypt/decrypt numbers to make it look like AES.
- Do not drop 90s, ML-KEM, or hybrid Kyber types just because standard Kyber512/768/1024 also exist.
```

---

## How AES and Kyber results should appear in the Results section

Use this as the product intent behind the prompt.

**Two families, one Results page.** AES-256 is a symmetric cipher. Kyber is a post-quantum KEM. The user ran both, so Results must show both. They are not the same algorithm.

**AES Select-all → five comparable rows.** AES-256-GCM, AES-256-OCB, AES-256-CCM, AES-256-CBC, AES-256-CTR. GCM/OCB/CCM are authenticated; CBC/CTR are not.

**Kyber Select-all → one row per Kyber type.** Typical types are Kyber512, Kyber768, and Kyber1024 (ML-KEM-512/768/1024). If the app also has 90s variants, extra implementations, or hybrid Kyber+AES options, each of those is its own row. Columns are keygen, encapsulate, decapsulate, and key/ciphertext sizes — not AES encrypt/decrypt.

**Different Kyber types stay distinct.** Kyber512 is not Kyber768. Kyber1024 is not “just Kyber.” Results should make the tradeoff obvious: higher parameter sets are stronger (category 1 → 3 → 5) and usually slower with larger keys.

**Hybrid runs stay linked.** If an experiment uses a Kyber type to wrap an AES-256 session key, one `runId` holds the Kyber KEM metrics and the AES bulk metrics together, with a hybrid badge naming both algorithms (example: `Kyber768 + AES-256-GCM`).

**Failures stay visible.** Unsupported OCB, CCM, or a missing Kyber type still appears as `unsupported`.

**Closed-loop navigation.** Experiment pages save on completion and jump to Results filtered by `runId`. Results can return to `/aes` or the Kyber page with the same selection restored when that is easy.

Suggested layout:

1. Overview: latest AES run + latest Kyber run
2. Filters: family, AES modes, Kyber types, status, date
3. AES run card and comparison table/chart
4. Kyber run card and comparison table/chart (one bar/row per Kyber type)
5. Hybrid card when Kyber+AES ran together
6. Per-algorithm detail (full metrics + config snapshot)

Reflection path:

- AES: config on `/aes` → one saved record per mode → Results AES table
- Kyber: config on the PQC/Kyber page → one saved record per Kyber type → Results Kyber table
- Hybrid: Kyber type + AES mode in one experiment → one `runId` with both metric blocks
- Same Results store, honest comparison views for each family
