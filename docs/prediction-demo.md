# From seeded tickets to a prediction response

The training script reads ticket records and associated route and snapshot data. It builds features and uses a seeded random split for train and holdout data. The prediction route validates an input request and delegates to the prediction module, which includes a fallback prediction path.

Keep the provenance of the example data with every result. The seeded data exercises training, feature preparation and serving. A random split of seeded ticket records is a prototype evaluation and gives limited evidence about future real-world journeys.

## Source files

- [Seed data](../backend/db/seed.py)
- [Training script](../backend/model/train.py)
- [Prediction and fallback code](../backend/model/predict.py)
- [Prediction API](../backend/routes/predict.py)
