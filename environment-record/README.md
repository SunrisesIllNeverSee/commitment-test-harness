# Environment record

This harness was moved to a patched environment on 2026-12-21 to clear Dependabot alerts, including four critical
Pillow advisories. This folder shows that the outputs did not change.

| File | What it is |
|---|---|
| `original/*.original` | The dependency files as they were at commit `2584855bc7d86a30d4620047ef0fd106aeaf774a`. Renamed so nothing installs or updates them by accident. |
| `original/environment.freeze` | The exact packages from the last green CI run on that commit (2026-12-01), installed on macOS. |
| `baseline.json` | Outputs of the unmodified harness code in that original environment. |
| `record_outputs.py` | Runs the harness on the canonical corpus and the sample signals, and writes every output. |
| `compare_outputs.py` | Exits 0 only when every value is identical to the baseline. There is no tolerance. |

## What was compared

For 24 signals: three extractors, summaries at six compression levels, the three transformations, the intersection, the
fidelity sweep and eight steps of recursive drift. Result: **336 values compared, 0 differ**, on macOS arm64 with Python 3.12, transformers 5.27.1, torch 2.16.0 and Pillow 13.0.0.

This covers `src/test_harness.py`. `src/deterministic_pipeline.py` (`facebook/bart-large-cnn`) and `src/harness.py` got the
same change but are not in the comparison.

## What changed in the code

transformers 5 removed the `summarization` and `translation` pipelines, so `src/seq2seq.py` makes the same model calls directly.
Models now load from pinned commits in the safetensors format instead of pickle files.

## Reproduce

```bash
pip install -r requirements.txt
pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl
python environment-record/record_outputs.py . data/canonical_corpus.json new.json
python environment-record/compare_outputs.py environment-record/baseline.json new.json
```

To rebuild the original environment, use Python 3.10, install `original/environment.freeze` and the same spaCy model, and check out
`2584855bc7d86a30d4620047ef0fd106aeaf774a` in a separate folder (`git worktree add ../original 2584855bc7d86a30d4620047ef0fd106aeaf774a`). Then run this folder's `record_outputs.py` with that copy's
harness folder as its first argument. That environment has known vulnerabilities, so use it only to check these results. CI runs the comparison on every dependency or harness change (`harness-regression`).
