<div align="center">

# Tallystick

**Governance as a byproduct of scoring.**

A serving layer around a credit model that makes four normally-separate projects —
reproducibility, adverse action reasons, fair lending testing, and model validation
documentation — automatic consequences of scoring one applicant.

### [→ Open the live site](https://tallystick-one.vercel.app/)

[Score an applicant in your browser](https://tallystick-one.vercel.app/#try) ·
[Walk through the platform](https://tallystick-one.vercel.app/walkthrough.html) ·
[Read a generated validation pack](docs/validation_pack_sample.pdf)

</div>

![The Tallystick landing page](images/01-landing-hero.png)

> This repository is a showcase. It holds screenshots, generated artifacts, and an
> explanation of how the system works — no source code.

---

## The problem

A lender can build a credit model in a week. Then they spend six months getting it
past model risk and fair lending review.

That second part is not a modelling problem. It is a documentation, evidence, and
reproducibility problem, and it is handled almost everywhere by people writing
documents about a model after the fact — a validation pack assembled by hand in
Word, reason codes mapped from feature names in a spreadsheet, a fair lending study
commissioned once a year, and an audit trail that is a separate system somebody
remembers to update.

Every one of those artifacts is *derivable* from the act of scoring. Tallystick
derives them.

**The governance layer is the product. The model is scaffolding.**

---

## What it does

### 1. Every decision is reproducible and tamper-evident

Scoring and recording are a single operation. There is no code path through the
service that returns a decision without writing it to an append-only, hash-chained
ledger — enforced by SQLite triggers, not by convention.

Retrieval answers the question an examiner actually asks: *explain the decision you
made on this applicant months ago, and prove it has not been altered.* The system
walks the chain from genesis, loads the exact model version the decision was pinned
to, and re-scores the stored application.

![Verify and replay](images/06-walkthrough-ledger.png)

Agreement to the last bit — `|stored − recomputed| = 0.0e+00` — is the claim, and it
is checked on every retrieval rather than asserted in a document.

Corrections never mutate history. An override writes a **new** row that supersedes
the old one, carrying the authenticated identity of whoever made it. There is no
UPDATE and no DELETE path in the ledger.

### 2. Reason codes are derived, not authored

Declines produce Regulation B principal reasons automatically, in both customer
language and a stable code.

The explanation uses SHAP contributions anchored to a background built from **real
applicants at the decision boundary**, so contributions sum to the decision margin —
how far this applicant sits from the cutoff — rather than to distance from a
population mean. "Your DTI is high relative to the average applicant" is not a reason
for a decline. "Your DTI is what put you below the line" is.

Each decline also carries a counterfactual, which is re-scored to confirm it is true
before it is shown.

![Scoring an applicant](images/02-scorer.png)

### 3. Fairness testing and alternative search as code

Three analyses that regulators treat as separate questions, kept separate:

| | What it asks | Result on the 2025 out-of-time frame |
|---|---|---|
| **Raw disparity** | Approval rate per group vs. the highest-rate group, with the four-fifths screen | **1 group** below the 0.80 screen |
| **Controlled disparity** | What survives controlling for legitimate credit factors | **−2.69 pp** for Hispanic applicants, *p* ≈ 3.8×10⁻²² |
| **Proxy detection** | How much a protected class can be reconstructed *from the features themselves* | Top feature **45×** the negative-control floor |

![Fair lending analysis](images/07-walkthrough-fairness.png)

Then the part almost nobody automates — **less discriminatory alternative search**.
Disparate impact doctrine asks whether a comparably effective, less discriminatory
model exists. Tallystick searches for one: 226 challenger models, evaluated on a
Pareto frontier over predictive power against controlled disparity.

> **A model with 1.1% lower AUC achieves 51% lower controlled disparity.**

![Pareto frontier over AUC and controlled disparity](images/10-lda-frontier.png)

That is a finding a lender needs to have an answer for. The system surfaces it
whether or not anyone wanted to ask.

### 4. The validation document writes itself

A **29-page** model validation pack, structured against the validation pillars of
**SR 11-7** and the technical documentation requirements of **EU AI Act Annex IV**.

Every figure in it is read from a generated artifact. None is typed by hand — which
is what makes it regenerable when the model changes, rather than rewritten.

**[→ Read the generated pack (PDF)](docs/validation_pack_sample.pdf)** ·
**[→ A generated adverse action notice (PDF)](docs/adverse_action_sample.pdf)**

---

## System architecture

```mermaid
flowchart TB
    subgraph ingest["Data"]
        H["FFIEC HMDA<br/>public LAR"] --> D["DuckDB<br/>feature build"]
    end

    subgraph train["Training — offline"]
        D --> M["LightGBM<br/>monotone constraints"]
        M --> R["Model registry<br/>version + hash pinned"]
    end

    subgraph serve["Serving — one operation"]
        A["Applicant<br/>no protected attributes"] --> S["Score"]
        R -.pinned.-> S
        S --> E["Threshold-anchored<br/>SHAP"]
        E --> C["Reason codes<br/>+ counterfactual"]
        S --> L[("Append-only ledger<br/>SHA-256 chain")]
        C --> L
    end

    subgraph govern["Governance — derived"]
        L --> V["Verify & replay"]
        R --> F["Fairness<br/>3 analyses"]
        F --> LDA["LDA search<br/>Pareto frontier"]
        V --> P["Validation pack"]
        F --> P
        LDA --> P
    end

    style L fill:#0d3b45,stroke:#4cc2d6,color:#e6e9ef
    style P fill:#0d3b45,stroke:#4cc2d6,color:#e6e9ef
    style serve fill:#11151a,stroke:#2a3038
    style govern fill:#11151a,stroke:#2a3038
```

### The structural guarantee

Protected attributes **cannot** reach a feature vector. This is not a policy anyone
has to remember — it is enforced in three places at once:

1. The applicant schema has no field for race, ethnicity, sex, or age. There is
   nowhere to put them.
2. The feature matrix builder raises `ProtectedLeakage` if one appears.
3. Protected attributes live only on the evaluation frame, which is used for
   measuring fairness and never for training.

The scoring form says so where a user can see it: *"There is no field here for race,
ethnicity, sex, or age. The request schema has no place to put them."*

Which is exactly why proxy detection matters — and why it is the third analysis
rather than an afterthought. Not collecting a characteristic does not prevent
reconstructing it. On this model, a set of features reconstructs race at
**0.73 macro-AUC**, and the strongest single proxy carries 45× the mutual information
of the negative control.

---

## How it works

| Layer | Approach |
|---|---|
| **Model** | LightGBM with monotone constraints, so more income can never lower a score. 11 features, no protected attributes. Test AUC **0.902**, out-of-time AUC **0.876** on 51,038 unseen 2025 applications. |
| **Ledger** | SQLite with WAL, append-only by trigger. Canonical serialisation, SHA-256 chained, single-writer. Verification is inductive — a suffix walk against a cached head — so integrity checks stay fast as the chain grows. |
| **Explanations** | SHAP `TreeExplainer`, interventional, with a background constructed to balance at the decision threshold. The construction is asserted at load, not assumed. |
| **Fairness** | Logistic AME with a fixed control set, an optimiser fallback chain for convergence, and multiple-comparison control. Proxy detection via normalised mutual information against a negative-control floor. |
| **LDA search** | 226 challengers over a hyperparameter and constraint grid, scored on the same frame with the same controls, reduced to a 21-model Pareto frontier. |
| **Documents** | Jinja2 → Chromium print-to-PDF. Twenty-nine pages in about thirty seconds. |
| **Browser demo** | The trained ensemble is exported to JSON and re-implemented in JavaScript, including exact interventional Shapley values. Verified against the Python: **0.00e+00** score difference, **4.6e-08** SHAP difference across boundary-straddling cases. |

The public site runs the model client-side, so scoring on the landing page is the
real ensemble producing real reason codes — not a recording.

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="images/05-walkthrough-score.png" alt="Scoring pane"><br><em>Scoring writes the record — one operation</em></td>
<td width="50%"><img src="images/03-ledger-chain.png" alt="Hash chain"><br><em>The hash chain, explained on the landing page</em></td>
</tr>
<tr>
<td width="50%"><img src="images/08-walkthrough-portfolio.png" alt="Portfolio review"><br><em>Portfolio review — the same guarantees in bulk</em></td>
<td width="50%"><img src="images/04-fairness.png" alt="Fairness analyses"><br><em>Three fairness questions, kept separate</em></td>
</tr>
</table>

The [walkthrough](https://tallystick-one.vercel.app/walkthrough.html) is not a
mockup. It is the real application, driven by Playwright against a running instance
until each pane holds genuine output, then captured. Every figure in it came out of
the system.

---

## Regulatory mapping

| Requirement | What the system produces |
|---|---|
| **ECOA / Regulation B** §1002.9 | Specific principal reasons on every adverse action, derived from the model's own attribution and rendered as a notice |
| **FCRA** §615(a), §609(g) | Score disclosure and key-factor content in the generated notice |
| **SR 11-7** | Conceptual soundness, outcomes analysis, and ongoing monitoring sections of the validation pack, generated from artifacts |
| **EU AI Act** Annex III 5(b), Annex IV | Creditworthiness scoring is high-risk; the pack follows the Annex IV technical documentation structure |
| **Disparate impact doctrine** | The less discriminatory alternative search, with an explicit Pareto frontier rather than a claim that none exists |

---

## What this is not

Stated plainly, because a governance tool that overstates itself is worse than none.

- **Not a fair lending opinion.** The system measures and documents. Whether a
  disparity is justified by business necessity is a legal judgement.
- **Not trained on real underwriting data.** HMDA records application outcomes, not
  creditworthiness — there is no FICO, no credit history, no verified income. The
  model predicts *origination*, which is a proxy for approval, and it inherits
  whatever historical bias produced those outcomes.
- **Not a decisioning system.** No adverse action is taken by anything here.
- **The four-fifths rule is a screening heuristic** borrowed from employment
  testing, not a legal standard for lending. It is reported as one signal among
  three, never as a verdict.

The [live site](https://tallystick-one.vercel.app/#limits) states these limits on
the page itself, not in a footnote.

---

## Try it

| | |
|---|---|
| **Score an applicant** | [tallystick-one.vercel.app/#try](https://tallystick-one.vercel.app/#try) — the real model, running in your browser |
| **Tour the platform** | [/walkthrough.html](https://tallystick-one.vercel.app/walkthrough.html) — all five panes, real output |
| **Read the pack** | [validation_pack_sample.pdf](docs/validation_pack_sample.pdf) — 29 pages, fully generated |
| **See a notice** | [adverse_action_sample.pdf](docs/adverse_action_sample.pdf) — Regulation B adverse action |
| **Request access** | [/request-access.html](https://tallystick-one.vercel.app/request-access.html) — an instance per institution |

<div align="center">
<br>
<sub>Built on public FFIEC HMDA data. Holds no customer records and connects to nothing.<br>
Figures on this page were measured on model v002 against 51,038 unseen 2025 applications.</sub>
</div>
