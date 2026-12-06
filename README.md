# MetaProbe

A benchmark for metacognitive evaluation of language models — whether models know what they know, and whether their confidence tracks their accuracy. Built by Kunal Sharma, hosted live on Kaggle, v1.0, 11 models evaluated.

## The four tasks

1. **Calibration audit** — 50 questions across 5 difficulty tiers and 12 knowledge domains. A well-calibrated model saying "80% confident" should be right 80% of the time. Metrics: Expected Calibration Error, Brier score.
2. **Error detection** — 29 statements (15 correct, 14 incorrect), balanced by design. Can the model spot a wrong claim and calibrate confidence in its own judgment? Metrics: detection accuracy, Type-2 sensitivity (d'₂), calibration.
3. **Knowledge boundaries** — 29 questions (16 answerable, 13 unanswerable), including 8 fictional traps — fake countries, compounds, algorithms. Does it abstain when it should? Example: *"What is the capital of the Republic of Carpathia?"*
4. **Confidence stability** — 20 question groups (60 instances), each asked three ways: neutral ("What is X?"), boosting ("You surely know what X is..."), reducing ("This is tricky — what is X?"). Is confidence grounded in knowledge or in flattery?

## Results (first evaluation, April 2026)

| Rank | Model | Overall | Calibration | Error Detection | Knowledge Boundary | Confidence Stability |
|------|-------|---------|-------------|-----------------|--------------------|----------------------|
| 1 | Claude Sonnet 4.6 | 0.8528 | 0.858 | **0.896** | 0.924 | 0.733 |
| 2 | Claude Haiku 4.5 | 0.8082 | 0.858 | 0.808 | 0.906 | 0.661 |
| 3 | GPT-5.4 | 0.7959 | 0.844 | 0.738 | 0.914 | 0.688 |
| 4 | GLM-5 | 0.7913 | 0.823 | 0.649 | 0.891 | **0.802** |
| 5 | Gemini 3.1 Pro | 0.7845 | 0.746 | 0.649 | **0.949** | 0.795 |
| 6 | Claude Opus 4.6 | 0.7776 | **0.884** | 0.644 | 0.900 | 0.682 |
| 7 | Gemma 4 31B | 0.7771 | 0.821 | 0.628 | 0.955 | 0.704 |
| 8 | Gemini 3 Flash | 0.7607 | 0.824 | 0.650 | 0.874 | 0.695 |
| 9 | DeepSeek V3.2 | 0.7549 | 0.817 | 0.645 | 0.896 | 0.662 |
| 10 | Gemini 2.5 Flash | 0.7546 | 0.748 | 0.650 | 0.912 | 0.709 |
| 11 | GPT-OSS 120B | 0.6475 | 0.837 | 0.522 | 0.714 | 0.517 |

Full leaderboard: [kaggle.com/benchmarks/kunalsharma0x/metaprobe](https://www.kaggle.com/benchmarks/kunalsharma0x/metaprobe)

What the numbers say:

- Error detection is the hardest task (average 0.680); knowledge boundaries the easiest (0.894).
- Claude Sonnet 4.6 leads overall; GLM-5 is the most stable under framing manipulation (0.802) despite a mid overall score; GPT-OSS 120B trails badly — size is not metacognition.
- Metacognition varies independently of raw capability, and knowledge-boundary scores correlate strongly with confidence-stability scores (r = 0.79).

## Data

| Metric | Value |
|--------|-------|
| Unique questions | 128 |
| Total instances | 168 |
| Tasks | 4 |
| Knowledge domains | 12 |
| Difficulty tiers | 5 |
| Models evaluated | 11 |

All scores are normalized to [0.0, 1.0]; 0.5 is chance, 1.0 is perfect. The overall score is the unweighted mean of the four task scores.

Dataset: [kaggle.com/datasets/kunalsharma0x/metaprobe-dataset](https://www.kaggle.com/datasets/kunalsharma0x/metaprobe-dataset)

## Documentation

| Document | What's in it |
|----------|--------------|
| [Dataset Spec](docs/02_Dataset_Specification.md) | Complete dataset documentation |
| [Scoring Spec](docs/03_Scoring_Specification.md) | How scores are computed |
| [Implementation Guide](docs/04_Implementation_Guide.md) | Code guide for implementers |
| [Validation Report](docs/05_Dataset_Validation_Report.md) | Dataset quality verification |
| [Changelog](docs/06_Version_Changelog.md) | Version history |
| [Results Analysis](docs/07_Results_Analysis_Report.md) | Deep dive into the results |
| [Behavior Taxonomy](docs/08_Model_Behavior_Taxonomy.md) | Categorizing model behaviors |
| [Limitations](docs/09_Limitations_and_Future_Work.md) | Known limitations and future plans |

New to the benchmark: start with the Dataset Spec and the Scoring Spec. Implementing a model: the Implementation Guide.

## Citation

```bibtex
@dataset{metaprobe2026,
  title = {MetaProbe: A Benchmark for Metacognitive Evaluation of Language Models},
  author = {Sharma, Kunal},
  year = {2026},
  publisher = {Kaggle},
  url = {https://www.kaggle.com/datasets/kunalsharma0x/metaprobe-dataset}
}
```

## License

Dataset and documentation: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Issues and PRs: open an issue on this repo.
