---
# Project page at /projects/<file name>/ and card on the Projects page.
#   major: true   large card in "Main projects" (Projects page and research
#                 line pages); the other projects are listed under "Other projects"
#   order         position (main projects first)
#   themes        research lines (ids in _data/themes.yml)
#   domains       application domains (ids in _data/domains.yml)
#   publications  ids in _data/publications.yml
#   software      ids in _data/software.yml
# Text written from the preprint (medRxiv, v1, July 2026). Odds ratios are
# left out on purpose until the peer-reviewed version is available.
title: Causal AI Clinician
subtitle: Causal models for the early haemodynamic management of septic shock
description: >-
  Causal models that combine intensive care data with expert clinical
  knowledge to recommend doses of intravenous fluids and vasopressors in the
  first hours of septic shock.
order: 6
major: true
status: completed
period: 2025–2026
role: Methodological development (PhD project of Giovanni Angelotti)
partners_short: IRCCS Humanitas, Milan
partners:
  - IRCCS Humanitas Research Hospital and Humanitas University, Milan
domains: [health]
themes: [causal]
thumbnail: /assets/img/projects/causal-ai-clinician-card.webp
figures:
  - src: /assets/img/projects/causal-ai-clinician.webp
    width: 1600
    height: 1041
    alt: >-
      Three panels. A multidisciplinary panel of experts defines the clinical
      question and the causal graph; the model is trained on MIMIC-IV with
      nested cross-validation; the model is validated on eICU by comparing
      the outcomes of patients treated as recommended and by its predictive
      performance.
    caption: >-
      The three phases of the study: (a) a multidisciplinary panel formalises
      the clinical question and encodes clinical knowledge in a causal graph;
      (b) the causal graph guides the training of the model on MIMIC-IV;
      (c) external validation on eICU, both interventional (outcomes of
      patients treated as recommended by the model) and predictive. Figure
      from Angelotti et al. (2026), medRxiv, CC BY 4.0.
publications: [angelotti2026causal]
software: [causal-ai-clinician]
---

## Challenge

Intravenous fluids and vasopressors are the first treatments for septic
shock, but patients respond to them in very different ways and the best dose
for an individual patient is uncertain. Models trained only to predict
outcomes from intensive care records can learn spurious associations, for
example because the sickest patients also receive the highest doses.

## Approach

Clinicians and methodologists defined together a causal graph that describes
how vital signs, laboratory values and patient characteristics influence
treatment decisions and outcomes. Guided by this graph, machine learning
models estimate for each patient the effect of different doses of fluids and
norepinephrine during the first six hours in intensive care on in-hospital
survival and on clinical improvement (a reduction of the SOFA score by at
least two points). The model recommends the doses with the largest expected
benefit. It was trained on 1,702 admissions from MIMIC-IV and validated on
1,434 admissions from the multicentre eICU database.

## Results

In the external validation, patients whose vasopressor doses differed from
the recommended ones had higher in-hospital mortality and improved less
often. The model reached a predictive performance similar to standard models
(AUROC 0.73 for survival) with about 65% fewer variables, and showed that the
response to treatment changes with the severity of the patient's condition.
The study is retrospective, and the recommendations are intended to support
the decisions of clinicians.
