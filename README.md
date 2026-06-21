# Assignment 5: BERT Fine-Tuning for Sentiment Classification
**Course:** CSCI 1460: Computational Linguistics  
**Institution:** Brown University  
**Term:** Spring 2026

Revisits the Assignment 1 sentiment classification task using pre-trained transformer models instead of bag-of-words. Compares four training strategies — untrained baseline, training from scratch, full fine-tuning, and partially frozen fine-tuning — demonstrating the impact of pre-training on both accuracy and training efficiency.

---

## Parts

| Part | Description | Key Technique |
|------|-------------|---------------|
| 1 | Baseline | Untrained `DistilBertForSequenceClassification`, `TweetDataset`, eval loop |
| 2 | Train from scratch | AdamW optimizer, linear LR scheduler, training loop |
| 3 | Fine-tuning | Pre-trained DistilBERT fine-tuned for 2 epochs (~75% test accuracy) |
| 4 | Frozen fine-tuning | Frozen embeddings + first 2 transformer layers; faster training, similar accuracy |

---

## Dataset

**Tweets_5K.csv** — 5,000 labeled tweets (same as Assignment 1). Split: 3,000 train / 1,000 validation / 1,000 test.

---

## Repository Structure

```
(5) BERT Fine-Tuning/
└── src/
    ├── Stencil.ipynb
    └── Tweets_5K.csv
```
