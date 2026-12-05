# CADD with Dr. NAM

Interactive, software-agnostic concept simulations for computer-aided drug design. Students learn **why** each step is done, **how** it works and **what the results mean**. Module 1 uses the **real COX-2 structure with celecoxib (PDB 3LN1)**; the docking poses, scores and compounds A, B and C are **mock** (no real docking is run). English only. Works on phone, tablet and computer with mouse or touch; no camera needed.

| Module | Status |
|---|---|
| 1. Molecular Docking | Ready |
| 2. Virtual Screening | Ready |
| 3. ADME Prediction | Ready |
| 4. Homology Modelling | Planned |

## One project, five connected modules
The course follows one story, **Project COX-2** (`data/case.json`): find a better anti-inflammatory drug that blocks COX-2. Order: 1 Virtual Screening → 2 Molecular Docking → 3 ADME Prediction → 4 Network Pharmacology → 5 Molecular Dynamics. Homology Modelling is stand-alone (it teaches the method on another protein, because COX-2 already has a structure; in a real project it would come first). The order lives in `js/modules/registry.js`.

Each module saves its decision in a *case file* (`js/case.js`, stored in the browser as `case`) and the next module uses it:
- **Screening** saves the student's shortlist → **Docking** shows it, then the student chooses a candidate (A, B or C, which are mock celecoxib analogues standing for three typical situations).
- **ADME** builds its report-card list from the docking choice (compounds B and C have RDKit-computed properties in `data/adme/drugs.json` → `extras`, labelled mock) and the screening shortlist, plus contrast compounds.
- **Network** carries the ADME picks forward in its story strip (target data exist only for celecoxib, the reference drug).
- **Molecular dynamics** runs the docking candidate as Run 2 next to celecoxib: B stays, A leaves the pocket, C moves around. All simulated.
Each module opens with a story strip showing where it sits and what the student brings in. If a student skips a module, sensible defaults are used. The "My record" page lists the project and downloads a project file.

## Module 1 — Virtual Screening
Pre-test → Why screen? (3D funnel and your own funnel numbers) → The library (45 real drugs in 3D property space, with an inspector) → Property filters (Lipinski and Veber, with false negatives) → Prepare (salts, duplicates, PAINS, charge, 3D) → Two methods (ligand-based shape overlay vs structure-based score, in the COX-2 pocket) → Did it work? (ROC curves, AUC, enrichment factor) → Pick hits (diversity, alerts, justification, report) → Post-test and survey.

**Real data:** the 45 drugs are real (18 known COX inhibitors and 27 drugs for other targets, including PAINS scaffolds). Properties (molecular weight, cLogP, polar surface area, donors and acceptors, rotatable bonds, Lipinski and PAINS flags) and the 3D shapes are computed with RDKit, and each shape was overlaid on the crystal celecoxib from 3LN1. **Mock:** the docking-style score (it is built from the real overlap and size plus pharmacophore features, with fixed noise) and the funnel numbers. Rebuild the data with `python3 tools/prepare-library.py` (needs `pip install rdkit numpy`). "Active" means a known COX inhibitor in the literature: please check each one before publication.

## Module 2 — Molecular Docking
Pre-test → Why dock? → Search and score → Prepare → Search box → Scoring → Validate (redocking, RMSD) → Analyse (layers of evidence) → Decide and justify (report) → Post-test and survey.

The pictures are interactive **3D cartoon-style molecules** (three.js, bundled in `vendor/`, works offline): a cut-open mock protein with a pocket, a ball-and-stick ligand, residue sticks, dotted hydrogen bonds and a 3D search box. Drag to turn, pinch or scroll to zoom. If a browser has no WebGL, the controls and feedback still work.

Every step opens with a "Why do we do this?" box and ends with a check of understanding.

## Module 3 — ADME Prediction
Pre-test → The journey (an animated 3D body based on the four-panel overview picture: mouth, stomach and gut, portal vein and liver with CYP enzymes, heart, brain and muscle, kidneys and bladder; a tablet travels the real route, blue dots are the drug and orange dots are metabolites; match failures to A, D, M or E) → Absorption (a BOILED-Egg style map of 45 real drugs, a movable probe, ESOL solubility and a "does the dose dissolve?" check) → pH and ions (Henderson-Hasselbalch curves and a membrane where only the neutral form crosses) → Metabolism (soft spots glowing on the real 3D molecule, predict the main reaction, compare with the known route) → Half-life (a concentration-time simulator with repeated doses) → Choose (an ADME report card for eight candidates, justification, report) → Post-test and survey.

**Real data:** the 45 drugs and their 3D shapes are the same as Module 1. cLogP (Crippen), polar surface area, ESOL solubility and the soft-spot atoms are computed with RDKit (`python3 tools/prepare-adme.py`). **Simplified or typical values:** the egg ellipses are a teaching approximation of the BOILED-Egg (Daina and Zoete, 2016), not the published model; the soft-spot finder uses simple structural rules; pKa values and pharmacokinetic values (F, V, half-life, ka) are rounded typical adult figures (`data/adme/teaching.json`). Please check them against a standard reference before publication. The pharmacokinetic maths (one-compartment oral model, AUC = F·D/CL, accumulation) is tested in `npm test`.

## Module 4 — Network Pharmacology
Celecoxib and inflammation. Steps: why a network → targets (tool thresholds and a live Venn diagram) → interaction network (confidence cut-off) → hubs (degree, betweenness, closeness; remove a node; study bias) → pathway enrichment (hypergeometric test, Benjamini-Hochberg, choice of background, bubble chart) → decide and download a report. The workflow follows the NAM-NPeasy protocol (Dr Nur 'Ainun Mokhtar).
- Real: the network mathematics (tested in `npm test`).
- Mock, and labelled as such: the data set (`data/network/network.json`, built by `tools/make-network-data.py`) is hand-written teaching data. Prediction probabilities, disease scores, interaction confidences, pathway sizes and the "studied" ratings are illustrative, not exports from SwissTargetPrediction, GeneCards, DisGeNET, STRING or KEGG. The "known" labels on celecoxib targets must be checked against the literature. To use real data, replace the file with exports in the same format.

## Module 5 — Molecular Dynamics
Celecoxib in COX-2 (3LN1). Steps: why simulate (the pocket with a drug that moves along simulated curves) → forces and time step (a real small MD engine in the browser: Lennard-Jones particles, velocity Verlet, energy conservation, blow-up with a large step) → temperature (thermostat, melting, equilibration, g(r)) → set-up workflow (put nine steps in order) → reading results (RMSD, ligand RMSD, distance, radius of gyration, hydrogen bonds, RMSF, discard slider, block-averaged errors) → decide (three runs, MM-GBSA, claims, report).
- Real: the particle simulation and the analysis maths (tested in `npm test`); from 3LN1 the radius of gyration, the crystallographic B-factors used for the RMSF reference line, and the geometry of the possible hydrogen-bond partners of celecoxib.
- Simulated, and labelled as such on screen: the three 100 ns celecoxib–COX-2 runs (protein and ligand RMSD, distance, radius of gyration, hydrogen-bond counts, RMSF, MM-GBSA values and the per-residue energy splitting). They come from a stochastic model in `tools/make-md-data.py` (correlated noise, relaxation, one ligand-escape event, one drifting run), not from GROMACS or another MD program. The 3D drug motion in step 1 is drawn from the simulated distance curve. To use real data, replace `data/md/runs.json` with series in the same format.
- Workflow wording follows the NAM-NPeasy protocol (Phase H).

## Stand-alone — Homology Modelling
Target: rat GluA2 N-terminal domain (PDB 3HSY, hidden as the "truth"). Candidate templates: GluA3 (3O21, 3P3W, 6FLR) and two unrelated proteins (1AKE, 3MHT). Steps: why model (Chothia-Lesk curve, 3D overlay) → choose a template → align (Gotoh affine gaps, BLOSUM62) → build a C-alpha model → validate (Ramachandran, environment check, expected error, reveal the true structure) → decide and download a report.
- Real data: coordinates and sequences from the PDB, prepared by `tools/prepare-homology.py` (Biopython + numpy). Citations come from the PDB file records.
- Simplified: the model is a C-alpha trace copied from the template (no side chains, no refinement), so it teaches the ideas but is not a substitute for MODELLER or SWISS-MODEL. The environment check and the empirical Ramachandran map are rough. The target structure is public and hidden for teaching only. Deep-learning predictors (for example AlphaFold) are named as an alternative.

## Handbook: glossary and appendices
`#/handbook` is the supplementary reference for the modules and the workbook (`data/glossary.json`, `data/handbook.json`; built by `tools/make-glossary.py` and `tools/make-handbook.py`).
- **Glossary:** about 165 terms and abbreviations with the full form, a plain definition, formulae where useful and the modules that use them. Search, filter by category or module, jump by letter, download as Markdown or CSV.
- **Abbreviations in the modules:** the first use of each abbreviation on a page is underlined (dotted). Click or tap it for a short definition and a link to the glossary entry. This runs on every module and workbook page (`js/handbook/annotate.js`).
- **Appendices:** A numbers and rules of thumb, B units and symbols, C formulae in plain words, D file formats, E tools by stage, F what is real, simulated or mock in each module, G ten questions to ask of any CADD result, H reading list and credits.
- **Print:** "Print the whole handbook" gives one printable page (use the browser's print to save a PDF).
- A test (`npm test`) fails if an abbreviation appears in the module text but is missing from the glossary, so the glossary cannot silently fall behind. The reading list was written from memory of the literature: check each reference before citing it.

## Project workbook (hands-on)
`#/project` is a guided **practice** notebook for a whole CADD project, done in whatever software the student is learning (AutoDock Vina, SwissADME, STRING, GROMACS, anything). **It is for use within this module only and must not hold real data:** students use the worked examples or practice numbers from their tutorial exercises, not real, confidential, unpublished or personal research data. It is not a research record or a laboratory notebook. This is stated on the home card, on every workbook page, in the downloaded files and report, and in the disclaimer. It does not run calculations: it records them and checks them.
- Eight stages: set-up, target structure, virtual screening, docking, ADME, network pharmacology, molecular dynamics, conclusions. Each has "why this stage", common mistakes, a link to the matching concept module, and fields for the numbers and decisions.
- **Automatic review** (`js/project/rules.js`, pure and tested): rule-based checks, shown live beside the form. Examples: no redocking test, redocking RMSD above 2 Å, choosing on the docking score alone, a funnel that grows, an overlap larger than either list, a time step that is too large, a single MD replica, an unconverged run, an energy quoted from a run where the ligand left, and calling a prediction proof. Computed columns: ligand efficiency, rule-of-five breaks, Veber.
- Two worked examples (`data/project/example.json`, all numbers made up): a careful project and one with typical mistakes, so students can see the checks fire and practise fixing them.
- **Outputs:** a Markdown report, a project file (JSON) to keep or send to a supervisor, and a **supervisor view** (`#/project/review`) that opens a student's file in the browser and shows the same checks, with a place to write comments and download them as a feedback file. Nothing is uploaded.
- Everything is stored in the browser only. Free text is not logged for research; only that a stage was opened.
- The wording is in `data/project/workbook.json` (built by `tools/make-workbook-spec.py`), the thresholds in `js/project/rules.js`. They follow common practice (redocking RMSD under 2 Å, STRING 0.7, FDR 0.05, rule of five) and should be checked by the supervisor.

## For educational research
- **Consent screen** (research / learning only) with a random participant code. No name, email or ID is collected.
- **Pre-test and post-test** with the same 10 concept questions (`data/docking/quiz.json`), with explanations after the post-test.
- **Usability survey** (System Usability Scale, Brooke 1996) plus three perception items.
- **Logging** of answers, mistakes and seconds per step. Everything stays in the student's browser (localStorage); the student downloads a **CSV** and submits it as the lecturer instructs. There is no server.
- Fill in `data/config.json` (`ethicsRef`, `contact`) before collecting data. Get ethics approval first.
- The CSV columns are `code, consent, type, module, step, item, value, time`.

## Run locally
```
npm run serve     # then open http://localhost:8080
npm test          # checks data, scoring, RMSD and SUS maths
```
No build step: plain HTML, CSS and ES modules.

## Put it on GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**. The site appears at `https://<owner>.github.io/<repo>/`.

## Artwork and disclaimer
The home-page banner is `assets/img/hero.webp` (2000 px, plus a 1000 px version); the earlier dark banner is kept as `hero-dark.webp`. The module pictures are in `assets/img/` (WebP, 1600 px and 800 px versions, loaded lazily with `srcset`). Add `name.webp` and `name-800.webp` and set `art` in `js/modules/registry.js` to use a new one.

**All illustrations are AI-generated and used for educational purposes** (supplied by the author). They are artistic, not to scale and not scientific data. This is disclosed on the site: a badge on each illustration, a notice on the home page and at the start of every module, the footer on every page, the About page and a full page at `#/disclaimer` (`js/disclaimer.js`). The "Chemistry with Dr. NAM" logo is AI-generated too and is named in the disclosure. A module picture that is not AI-generated can be flagged with `aiImage: false` in the registry, which removes its badge. The 3D views and charts inside the modules are drawn by the site. If you publish, state the image source as the journal requires.

## Structure
| Path | What |
|---|---|
| `index.html`, `css/` | Page shell, Dr. NAM tokens (`tokens.css`), styles |
| `js/main.js` | Router, home, "My record", About |
| `js/eval.js`, `js/store.js` | Consent, tests, survey, CSV export; local storage |
| `js/modules/registry.js` | List of modules (add one here to add a module) |
| `js/modules/flow.js` | Shared flow for every module: intro, consent, pre-test, steps, post-test, survey |
| `js/modules/docking/` | Module 2: `index.js` (its steps) and one file per step |
| `js/modules/adme/` | Module 3: `stats.js` (pure maths: egg map, ESOL classes, ionisation, pharmacokinetics), `scenes.js` (3D journey and molecule inspector) and one file per step |
| `data/adme/` | `drugs.json` (RDKit properties, soft spots), `teaching.json`, `quiz.json`; built by `tools/prepare-adme.py` |
| `js/modules/screening/` | Module 1: `stats.js` (pure maths: filters, ROC, enrichment), `scenes.js` (3D cloud, funnel, inspector) and one file per step |
| `js/viewer3d.js` | 3D viewer and cartoon parts (atoms, bonds, pocket, box, labels) |
| `js/modules/docking/geom.js` | Pure 3D maths (poses, RMSD, toy scoring function), tested in Node |
| `data/screening/` | `library.json` (real drugs, RDKit properties and 3D shapes), `teaching.json`, `quiz.json`; built by `tools/prepare-library.py` |
| `data/docking/` | `quiz.json`, `mock.json` (teaching text, mock poses, scores and compounds), `cox2.json` (real 3LN1 coordinates, generated) |

## The protein structure (COX-2, PDB 3LN1)
The 3D scene shows the real structure of human COX-2 with celecoxib (RCSB Protein Data Bank entry 3LN1, chain A; coordinates are free to use). `tools/prepare-pdb.mjs` turns the PDB file into `data/docking/cox2.json` (ribbon trace, ligand, haem, pocket residues and nearby atoms, centred on the ligand): `node tools/prepare-pdb.mjs path/to/3LN1.pdb`. A trimmed copy of the file is kept in `data/docking/3LN1_chainA.pdb`.

Residue labels use the usual COX-2 literature numbering (His90, Gln192, Arg513 form the selective side pocket; Arg120 and Tyr355 guard the channel entrance). The PDB file's own numbers are 14 to 15 lower.

Please add the full reference for the structure from the RCSB page (the entry's primary citation) in any publication.

## Teaching content
The protein and celecoxib are real. All docking poses, scores and the compounds A, B and C are **mock**. The science and wording should be reviewed by the lecturer before use. Parts of the software were written with an AI coding assistant (Claude) under the author's direction.

## Licence
The code is free to use under the [MIT licence](LICENSE). The logos in `brand/` stay with their owners (see `brand/README.md`).
