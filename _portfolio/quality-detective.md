---
title: "Quality Detective: Finding the recurring quality problems that cost a plant the most"
excerpt: "Hackathon build (Diggibyte x Databricks Business Value Hackathon, 2026): a Databricks app that finds recurring defects in production, sensor and complaint data, proves the root cause, puts a SEK figure on each one, and drafts a fix that a person approves.<br/>"
collection: portfolio
---

**Stack:** Databricks (Asset Bundles, serverless jobs, Delta tables in Unity Catalog, SQL warehouse) · PySpark · scikit-learn (`HistGradientBoostingRegressor`) · SHAP · MLflow · `ai_query` · Genie · Databricks Apps (Streamlit) · AI/BI dashboard

**Repo:** [github.com/PranavC225/quality-detective-2hero](https://github.com/PranavC225/quality-detective-2hero)

**Event:** Diggibyte x Databricks Business Value Hackathon, 1 December 2026. Team 2Hero, two people. I built the data generator, the pipeline, the detection and ML, and the app; my teammate built the pitch deck, the executive dashboard and the demo script.

## Problem

The jury question was: "If you were the general manager, would you invest in putting this into production?"

A plant's weekly report says the defect rate is 1.57%, which looks fine. But the cost of poor quality (scrap, rework, complaint handling and field failures) adds up to about two million SEK every 90 days, and a large share of it comes from a few recurring problems. Each one only shows up when you join four sources that live in different systems: production batches, machine sensors, quality inspections and customer tickets.

## Approach

A quality manager opens the app and gets four views:

1. **Plant risk:** 90-day cost of poor quality, defect rate and complaints, plus the machines drifting toward a quality escape right now.
2. **Business case:** the predicted saving and payback of fixing each issue, with a low case next to it.
3. **Issue RCA:** for one recurring issue, the evidence (lift by machine, shift and supplier lot, the sensor trend, the linked customer tickets), a plain-language explanation and a drafted 8D or lot quarantine. The app never acts: a person approves or rejects, and the decision is written to an audit table.
4. **Ask:** questions answered over the same gold tables through a Genie space.

The data is synthetic: a seeded generator builds a 120-day pump-housing plant with three lines, nine CNC machines, four suppliers and 25 customers. It plants three problems with known answers (a bearing drifting on one machine, three bad supplier lots, a skipped night-shift calibration). Their ground truth lives in a separate schema that only the evaluation job can read; the app, the pipeline and Genie have no access to it.

## Architecture

```mermaid
flowchart LR
    G[Seeded generator] --> B[Bronze<br/>raw Delta]
    B --> S[Silver<br/>typed, quality rules]
    S --> GO[Gold<br/>batch quality, daily KPI, COPQ]
    GO --> L[Lift analysis<br/>z-test, recurring weeks]
    GO --> M[Early-warning model<br/>GBM + SHAP, MLflow]
    GO --> T[Ticket extraction<br/>ai_query, keyword fallback]
    L --> I[Issue cards<br/>SEK per issue]
    T --> I
    I --> A[Databricks App]
    M --> A
    A --> H[Person approves<br/>8D / quarantine]
    GO --> GE[Genie space]
    E[Eval schema<br/>hidden answer key] -.-> EV[Eval job]
    I -.-> EV
```

**Flow:** one command (`databricks bundle deploy && databricks bundle run qd_build`) runs the whole build on serverless compute. The lift analysis compares each machine, shift, line-shift, supplier, lot and product against the plant baseline for each defect type, and keeps a finding only if it has a lift of at least 2, p < 0.01 on a two-proportion z-test, at least 20 excess defects, and recurs in at least three distinct weeks. Overlapping findings merge into one issue card, ranked by excess cost. The early-warning model predicts next-day defect rate per machine from lagged sensor statistics, hours since calibration, lot and shift mix, and writes its SHAP top drivers next to each risk band. Customer tickets are classified with `ai_query` and linked back through shipment and batch to the machine and lot.

## Why this stack

- **Databricks only:** the event rules required data, compute and models on the platform, so the pipeline, the model, the app and the chat all run in one workspace under Unity Catalog permissions.
- **Statistics first, LLM second:** the SEK figures and the root causes come from tests and one small cost table. The LLM writes the explanation and the 8D draft, and falls back to rules when no model is available.
- **A hidden answer key:** planting problems with known answers made it possible to check the detection instead of asserting it.
- **Human approval in the loop:** quarantining a lot or opening an 8D has consequences, so the app only writes proposals.

## Results

All numbers are from the build on the synthetic plant, on 1 December 2026.

- **Detection:** all three planted problems were caught and correctly ranked by the hidden evaluation.
- **Biggest issue:** three consecutive lots from one supplier ran at 34 times the plant's baseline porosity rate: 572,000 SEK of excess cost and 51 linked customer tickets, arriving 10 to 25 days after shipment.
- **Avoidable cost:** the three recurring issues add up to 888,000 SEK in 90 days, and every figure reconciles to one documented cost model.
- **Early warning:** the drifting machine was flagged high risk 16 days before its 7-day defect rate first crossed 5%.

Caveats:

- The data is synthetic with planted problems, so detecting them is a check of the method, not proof on a real plant.
- Plant-wide, the early-warning model's MAE is roughly in line with a naive 7-day trailing average, because most machines are quiet. Its value is on the machine that is not flat, where it moved 16 days before the trailing average could.

## What I learned

- **Put a currency on every finding.** "Lift 34x" does not answer the jury question; "572,000 SEK and 51 complaints" does.
- **Plant the answer, then hide it.** A separate evaluation schema the app cannot read made "we found all three" a checkable claim.
- **Report the honest model metric.** The plant-wide MAE was no better than a trailing average, and saying so made the 16-day lead time on the one drifting machine more credible, not less.
- **Keep the LLM away from the numbers.** It explains and drafts; the tests and the cost table decide.
