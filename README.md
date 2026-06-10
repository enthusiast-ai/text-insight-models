# Text Insight API — models

Trimmed int8 ONNX text classifiers, distributed as release assets and
downloaded by the API's `scripts/fetch_models.py`.

- `multi_sentiment` — derived from [cardiffnlp/twitter-xlm-roberta-base-sentiment](https://huggingface.co/cardiffnlp/twitter-xlm-roberta-base-sentiment), vocabulary trimmed to Latin scripts (250002 → 112650 tokens)
- `multi_toxicity` — derived from [gravitee-io/distilbert-multilingual-toxicity-classifier](https://huggingface.co/gravitee-io/distilbert-multilingual-toxicity-classifier) (OpenRAIL++), vocabulary trimmed to Latin + Cyrillic scripts (119547 → 82469 tokens)

Trimming removes embedding rows of unused scripts only; tokenization and
logits are verified bit-identical for the supported languages.
