# LLM Classification of Environmental Evidence in Agrivoltaics Research

An independent, exploratory pilot comparing a large language model's (LLM) classifications of environmental evidence in agrivoltaics research with manually assigned human reference labels. This is a personal research project; it is not affiliated with or endorsed by the Stockholm Environment Institute (SEI).

## Research question

Can a large language model distinguish between observed, modelled and proposed environmental outcomes in agrivoltaics research?

## What I did

- Screened titles and abstracts for environmental themes, including pollinators, biodiversity, soil, habitat, ecosystem services and vegetation.
- Manually selected 39 abstracts to cover different evidence types and challenging cases. The sample was purposive, not random.
- Defined five labels: `observed`, `modelled`, `proposed`, `multiple` and `unclear`.
- Developed human-assigned working reference labels and compared them with classifications from a separate Claude run.
- Compared the classifications using Python and the standard library, calculating exact agreement, Cohen's kappa, confusion matrices and per-class metrics.
- Reviewed five disagreements against the annotation rules and recorded a separate, provisional interpretation.

## Main result

The Claude classifications matched the original human reference labels for **34 of 39 records (87.2%)**, with a nominal Cohen's kappa of **0.820**.

All five disagreements involved Claude assigning `unclear` where the original human reference assigned either `observed` or `proposed`.

These results represent agreement within a small, purposively selected pilot sample. They are not a general accuracy estimate or evidence of validated LLM performance. The original human labels are working annotations, not an independently verified gold standard.

A separate provisional review examined the five initial disagreement cases individually. Three cases were provisionally reclassified to align with the original human reference labels, while two remained unchanged. Following this review, agreement increased from 34/39 (87.2%) to 36/39 (92.3%), with Cohen's kappa increasing from 0.820 to 0.894. This secondary result is reported separately and does not constitute independent validation; it should not be interpreted as a revised estimate of the LLM's initial classification performance.

## Annotation provenance

Some annotation work followed prior exposure to AI-generated labels from a different assistant. The Claude classifications evaluated in this pilot came from a separate run. The comparison should therefore not be described as fully blind or as independent expert validation.

## Reproduce the metrics

Requires Python 3; no third-party packages are needed. From this folder, run:

```bash
python evaluate_pilot.py
```

The script checks the 39 records and label values, calculates the primary comparison against the original human labels and the secondary comparison against the provisionally reviewed labels, and writes the results to `reproduced_metrics.json`.

## Files

- `matched_labels_public.csv` — record metadata, original human labels, Claude labels and provisional review notes. Publisher abstracts and copied supporting phrases are intentionally excluded.
- `evaluate_pilot.py` — reproducible metric calculations.
- `results_summary.md` — interpretation, disagreement review and limitations.
- `reproduced_metrics.json` — generated metric output after running the script.

## Visualisations

### Classification and evaluation

Classification distribution

![Classification distribution](figures/classification_distribution_redesigned.png)

Confusion matrix

![Confusion matrix](figures/confusion_matrix_redesigned.png)

Per-class performance

![Per-class performance](figures/per_class_performance_redesigned.png)

### Environmental evidence in the research sample

Environmental domains

![Environmental domains](figures/environmental_domains.png)

Evidence basis

![Evidence basis](figures/evidence_basis.png)

Outcome direction

![Outcome direction](figures/outcome_direction.png)

Research approaches

![Research approaches](figures/research_approaches.png)

![Case-level analysis of classification disagreements](figures/disagreement_case_analysis_redesigned.png)

## Limitations

- Only 39 purposively selected abstracts were evaluated; the results may not generalise to other samples, topics or prompts.
- Classification was based on abstracts, not full texts.
- The human labels are working reference annotations, not an independently verified gold standard.
- Some annotation work followed prior exposure to AI-generated labels from a different assistant; the evaluated Claude run was separate.
- The disagreement review is provisional and based on abstracts only; it was not independently validated by another researcher.
- No original human examples were labelled `unclear`, so performance for that category cannot be meaningfully assessed against the original reference labels.
- The `multiple` category contains only three human-reference examples, making its per-class metrics unstable.
- LLM confidence values, where supplied in the source run, are self-reported and are not calibrated probabilities.
- Agreement does not establish that either the human or LLM classifications are objectively correct.

This repository documents an exploratory research and learning exercise, not a full systematic review, validated classifier or claim of general LLM reliability.
