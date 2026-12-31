# Umbra Exam – Solution and Verification Report

## Application overview
Umbra is an inherited full-stack observatory campaign application. The repository has a NestJS backend, React browser console, scientific services, a persistent SQL.js local store or PostgreSQL network store, Redis cache, metrics, Docker Compose services, command-line rehearsal scripts, and tests. The solution preserves the original repository structure and data formats.

## Scientific model
- Candidate disks are weighted hypotheses; prior probabilities are each weight divided by total candidate weight.
- For station `(x,y)` and candidate centre `c`, radius `R`, `d=|y-c|`. If `d>=R`, result is MISS. Otherwise `L=sqrt(R²-d²)`, contact network times are `1000(x-L)/v` and `1000(x+L)/v` ms, rounded to nearest integer with JS `Math.round` (half toward positive infinity). Local times are network times plus signed station clock.
- Station weather probability comes from the logistic model in `data/model.json`, using cloud cover, humidity and wind transforms.
- Plan score sums the prior-weighted pairwise distinction probability. Per weather zone, the maximum q among stations distinguishing that candidate pair is used; independent zones combine as `1-product(1-m)`.
- The optimizer enumerates feasible subsets up to catalogue limit and budget, scoring each and reporting examination count.
- Reconstruction multiplies prior by evidence likelihood. HIT timings use a 200 ms Gaussian error model with likelihood .98; inconsistent HIT likelihood .02. MISS is .98 if predicted no contact and .02 if a contact was expected. CLOUD is neutral. Probabilities are normalised and ranked.
- Review verdict requires at least two non-cloud reports and top posterior ≥.80; otherwise Inconclusive.

## Campaign workflow
1. Director logs in, opens a lowercase campaign id, selects sites or runs optimiser, saves the plan and locks.
2. Observer logs in from another browser/session and submits MISS/HIT/CLOUD reports, including revisions.
3. Analyst views posterior, review, earlier decision snapshots, and station-omission review.
4. Director seals campaign. Journal retains decisions and snapshots for replay/export.

## Forecast evaluation
The supplied archive is synthetic and has 120 nights. Training/evaluation scripts compare constant baseline and logistic model, preserving the defined fitting, development and test split. Run `npm run train` and `npm run evaluate` to produce reproducible metrics. Do not report invented metrics: paste actual command output into the final submission after running in the exam environment.

## Commands
See `SOLUTION_COMMANDS.md` for exact Windows PowerShell, bash, local and Docker commands.

## Submission checklist
- Include source, tests, original data, `SOLUTION_COMMANDS.md`, this report, and screenshots/console output.
- Exclude `node_modules`, `.env`, local DB, exported private campaign data, and generated `public`/`dist` build folders from the submitted source ZIP.
- Run `npm ci`, `npm run build`, `npm test`, and `npm start` from a clean copy.
- While service runs, execute smoke/field/load commands and capture outputs.
- Make a catalogue change and show it changes a computed result or feasibility.
- Include the real final model metrics, pair-score output, campaign version history, role sessions, and replay evidence.
- Rename ZIP to your roll number as required by the exam sheet.

## Known review items
The starter source is substantial and includes key workflows, but should be verified against the full operating agreement. In particular, check and if needed correct: HIT/MISS validation, duplicate command idempotency (same key but changed payload currently may replay), campaign catalogue/model snapshot immutability, event correction and revision history, sealing criteria, tie tolerance/lexicographic tie-break, all assessed catalogue validation, plan comparison, chart axes/time cursor, weather-model alternatives/calibration bins, and load/replay evidence. Do not claim these are implemented or verified unless tested in the final build.
