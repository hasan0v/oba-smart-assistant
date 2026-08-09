# Evaluation plan

OBA contains several AI capabilities with different success criteria. Each capability must be evaluated independently before any combined business claim is made.

## Capability matrix

| Capability | Offline metrics | Product checks |
|---|---|---|
| Recommendations | Precision@k, Recall@k, NDCG@k, catalogue coverage | Add-to-cart rate, diversity, cold-start quality |
| Demand forecasting | MAE, WMAPE, bias by horizon and category | Stockout and overstock decision usefulness |
| Complaint classification | Macro F1, per-class recall, confusion matrix | Correct routing and human override rate |
| Sentiment analysis | Macro F1 and calibration | Actionability and false-escalation rate |
| Voice search | Intent accuracy and entity extraction F1 | Task completion and correction rate |

## Data protocol

- Separate train, validation, and time-based test windows.
- Prevent the same user, product event, or future sales period from leaking across splits.
- Version feature definitions, preprocessing, dataset snapshots, and random seeds.
- Use synthetic data only for functional demonstrations, never as evidence of production accuracy.
- Remove or pseudonymize customer identifiers before model development.

## Baselines

Every model must beat a simple baseline that a reviewer can understand:

- popular-items and category-popularity recommendations;
- seasonal-naive and moving-average forecasts;
- majority-class and keyword classifiers;
- exact or fuzzy text search for voice-query fallback.

## Slice analysis

Report results by product category, demand volume, new versus returning users, cold-start products, forecast horizon, and complaint class. Aggregate metrics must not hide a weak business-critical slice.

## Operational checks

- median and p95 API latency;
- model load and inference failures;
- stale-feature and stale-model detection;
- fallback behavior when Redis, the model artefact, or an external provider is unavailable;
- traceability from a recommendation or forecast to its model version.

## Current evidence status

The repository documents model approaches and includes demonstration data, but it does not yet publish a reproducible evaluation report. Claims should therefore describe implemented capabilities, not production lift or accuracy. The next milestone is a versioned evaluation command that emits machine-readable metrics and a dated model card.
