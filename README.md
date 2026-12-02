# Ensemble-Driven Multimodal Fake News Detection System

**Status: archived research notebook.** This is the original exploratory work. The maintained successor is [fake-news-detector](https://github.com/atishay01/fake-news-detector), which has a tested codebase, a pinned model and a deployable app. Use that repo for anything beyond reading.

## What the notebook does
`Multimodal_FakeNews_Detection.ipynb` (written for Google Colab):
- Preprocesses article text and embeds title and description with BERT.
- Downloads article images from web pages and embeds them with a pre-trained ResNet-50.
- Concatenates text and image embeddings, trains classifiers on them, and combines the text-only and image-based predictions with a majority vote.
- Trains a separate text classifier on the Fake/True news CSV dataset.

## Limitations
- The notebook reads data from the author's private Google Drive (`BBC_sample.csv`, `Fake.csv`, `True.csv`), which are not in this repo, so it cannot be re-run as is.
- No metrics are reported here. Run outputs live inside the notebook and have not been independently reproduced, so treat them as unverified.
- Image downloading fetches arbitrary URLs without validation; do not reuse that code in a server (see `safe_fetch.py` in fake-news-detector for a safer version).
- Dependencies are unpinned.
