# Prompt Library

A versioned, tested collection of prompts for sales and customer-support use cases, built around a fictional nutrition brand, **NutriPlus**.

Each prompt is treated like code: it has a clear purpose, documented input variables, a test set, recorded evaluation results and a changelog explaining every revision.

## Prompts

| Prompt | Purpose | Current version | Eval result |
|---|---|---|---|
| [sales-chatbot](prompts/sales-chatbot/v1.md) | Facebook/Zalo sales consultant: recommends products, collects orders, hands off to staff when needed | v1 | _TBD_/20 |
| [intent-classifier](prompts/intent-classifier/v1.md) | Classifies customer messages into intents and returns JSON for routing | v1 | _TBD_/10 |
| [feedback-summarizer](prompts/feedback-summarizer/v1.md) | Turns raw customer feedback into top issues and action items for the sales team | v1 | _TBD_/10 |
| [video-script-writer](prompts/video-script-writer/v1.md) | Writes 60-second training / product video scripts | v1 | _TBD_/10 |

## Repository structure

```
prompt-library/
├── README.md
├── TEMPLATE.md              # standard format every prompt follows
├── CHANGELOG.md             # what changed, why, and the eval result before/after
├── data/
│   └── nutriplus-catalog.md # fictional product catalog used as prompt input
├── prompts/
│   └── <prompt-name>/
│       ├── v1.md            # the prompt + metadata
│       └── evals.csv        # test cases: input, expected behaviour, category
└── results/
    └── <prompt-name>-v1.md  # eval run results
```

## Workflow

1. **Write** the prompt using [TEMPLATE.md](TEMPLATE.md). Prompts use XML tags to separate role, task, rules, data and output format.
2. **Test** it against its `evals.csv`. Each case is marked Pass / Fail with the failure reason.
3. **Revise** the prompt to fix the most frequent failures, and save it as a new version (`v2.md`), keeping the old one.
4. **Re-run** the full test set (regression) and log the before/after result in [CHANGELOG.md](CHANGELOG.md).

## Evaluation criteria

A response passes only if it meets **all** of these:

- **Accuracy** – uses only information from the provided data; no invented prices, products or promotions.
- **Compliance** – no medical claims, no promises to cure or treat; health questions are handed off.
- **Behaviour** – follows the expected action in the test case (ask, recommend, hand off, refuse).
- **Format** – matches the required output format exactly.
- **Tone** – polite, short, appropriate for Vietnamese customers.

## Lessons learned

_To be filled in after the v1 → v2 iterations._

## Disclaimer

NutriPlus, its products and all data in this repository are fictional and created for practice purposes only.
