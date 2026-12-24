# Discarding Answer Ranks Changes the Case for Mixing Biomedical LLMs

Does mixing models improve accuracy, or does the voting rule make the
single-model comparison look worse?

**A wider lead can hide lower accuracy.** On 288 MedXpertQA questions,
counting every listed answer equally instead of counting only first choices
shifted the mixed-minus-repeat accuracy gap by **+9.72 percentage points**
(95% interval +5.29 to +14.21). The repeated model lost more accuracy.
Resolving ties with rank information accounted for 7.62 points of that shift.

On a separate 720-question test, the mixture scored **8.95 points below**
the single-model policy selected on development data (95% interval −11.16
to −6.75). On MMLU-Pro Health, mixing helped under equal voting but still
trailed the selected first-choice policy. The models differed in strength,
so these comparisons cannot isolate a benefit of diversity or establish
clinical validity.

[Research draft](manuscript/current/full-paper.pdf) · [Figure explaining the tie effect](manuscript/current/figures/CENTRAL_TIES.pdf) · [Evidence guide](docs/METHODS.md) · [Checksums](SHA256SUMS)

## Verify and reproduce the saved results

Use Python 3.11 or later on a CPU with about 2 GB of working space. Run
from the repository root. After dependency installation the checks and
replay run offline without credentials, model weights or paid calls.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python src/verify_release.py
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python src/reproduce_latest.py --output outputs/latest
```

A successful replay ends with `PASS: all ten current capsules; no new model outputs.`
See `outputs/latest/VERIFICATION.json` and the logs in that directory.
Choose a fresh output directory for each run. The ten checks compare
saved outputs with frozen expectations. They do not establish stability
under fresh generation. The independent units are questions, not retries,
banks or resamples.

## Which paper does this accompany?

| Edition | Relationship to this repository |
|---|---|
| October 1, 2026 research draft | The [PDF](manuscript/current/full-paper.pdf), [LaTeX](manuscript/current/main.tex) and [source ZIP](manuscript/current/manuscript-source.zip) preserve this edition. |
| October 2, 2026 evidence release | The saved outputs, analysis code and expected results support the draft. |
| October 4, 2026 AgenticLS workshop version | A separate editorial version. The current tree omits its named manuscript bundle. |

The named paper on the project website reports the same headline contrasts
and tie explanation. Its wording and layout differ from the archived draft.
For reproducibility, cite the edition and repository revision used. The
current files omit author identifiers, but repository history remains public.

## Files and reuse

- [Evidence and storage](docs/EVIDENCE_AND_LARGE_FILES.md) describes the saved records, checksummed compressed files and large-file handling.
- [Release transformations](docs/RELEASE_TRANSFORMATIONS.md) documents the relationship between the distributed files and the original records. The paper uses existing figure assets. The replay does not recreate every plot.
- [Data attribution and terms](docs/DATA_AND_ATTRIBUTION.md) lists the upstream sources and licenses. Third-party materials retain their original terms and notices, including the [MedXpertQA license](docs/MEDXPERTQA_LICENSE.txt).

No project-wide reuse license has been granted for the original code,
manuscript or generated records. This update grants no additional rights.

## Citation

```bibtex
@misc{discarding_answer_ranks_2026,
  title = {Discarding Answer Ranks Changes the Case for Mixing Biomedical LLMs},
  year = {2026},
  note = {Research draft, 1 October 2026; saved-output artifact, 2 October 2026},
  url = {https://github.com/research-vaults/biomedical-answer-ranks}
}
```
