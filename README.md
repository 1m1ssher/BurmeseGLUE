# BurmeseGLUE

A multi-task evaluation benchmark for Burmese natural language understanding, structured after the GLUE benchmark for English. Four tasks, one format, reproducible baselines — so that anyone evaluating Burmese NLP models is measuring the same things on the same splits.

The motivation is simple: Burmese is a low-resource language, and without a shared benchmark, every paper or project defines its own test set and metrics, which makes results incomparable. BurmeseGLUE fixes the splits, the data format, and the metrics.

## Benchmark Composition

| Task | Task type | Input | Output | Metrics |
| --- | --- | --- | --- | --- |
| Sentiment Classification | Classification | Burmese sentence | Sentiment label | Accuracy, Macro-F1, Precision, Recall |
| Named Entity Recognition | Sequence labeling | Burmese tokens | Entity tags | Span-level F1, Precision, Recall |
| Sentence Similarity | Regression | Sentence pair | Similarity score | Pearson, Spearman correlation |
| Question Answering | Extractive span QA | Context + question | Answer span | Exact Match, Span-level F1 |

All datasets use a consistent JSON Lines format with fixed 70/15/15 train/val/test splits, so a score reported on BurmeseGLUE is reproducible by anyone who downloads the same data.

## Quick Start

```bash
git clone https://github.com/1m1ssher/BurmeseGLUE.git
cd BurmeseGLUE
pip install -r requirements.txt
pip install -e .
```

Download the task datasets (or pick individual tasks):

```bash
python scripts/download_data.py --tasks all --data_dir ./data
python scripts/download_data.py --tasks sentiment,ner --data_dir ./data
```

Train a baseline on one task:

```bash
python scripts/train.py \
  --task sentiment \
  --model baseline \
  --output_dir ./runs/sentiment_baseline
```

Run the full benchmark on a transformer model:

```bash
python scripts/benchmark.py \
  --model xlm-roberta-base \
  --output benchmark_results.json
```

## Why Burmese Is Hard, Briefly

Burmese script has no word boundaries — tokenization itself is a research problem — morphology is agglutinative, and pretraining data in Burmese is scarce relative to high-resource languages. Out of the box, multilingual models (mBERT, XLM-RoBERTa) typically trail their English performance on these tasks by a wide margin, which is exactly the gap this benchmark exists to measure and close. Baseline implementations for both TF-IDF + linear models and transformer models are included so you have a floor to beat before pulling anything heavier.

## Data Format

Sentiment and similarity use plain `text`/`label`/`score` JSONL records; NER uses `tokens` + `ner_tags`; QA uses `context`, `question`, and `answers` spans. Full schema examples for each task are in `examples/`, and the download script documents each source dataset's license and attribution.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `scripts/` | Data download, training, and full-benchmark evaluation |
| `burmeseglue/` | The Python package: loaders, metrics, and dataset registry |
| `configs/` | Model and task configuration files |
| `data/` | Downloaded dataset storage (populated by `download_data.py`) |
| `examples/` | Per-task JSONL schema examples |

## Contributing

Corrections to datasets, new Burmese datasets that fit the format, metric fixes, or better baselines — issues and pull requests welcome. If you add a dataset, please note its license and provenance.

## Citation

If you use BurmeseGLUE in a paper or report, please cite the repository:

```bibtex
@software{burmeseglue,
  author = {wh1sky02},
  title = {BurmeseGLUE: A Benchmark for Burmese Natural Language Understanding},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/1m1ssher/BurmeseGLUE}
}
```

## License

See `LICENSE`. Dataset licenses vary by source and are documented in the download script.
