# Content Moderation Filter Prototype

A simple, rule-based (keyword/regex) content moderation filter for classifying
LLM-generated text as **safe** or **flagged**, built as a lightweight
prototype of an AI safety mechanism.

## What it does

`moderation_filter.py` takes a piece of text (representing an LLM output) and
checks it against six harmful-content categories:

| Category | Examples of what it looks for |
|---|---|
| `violence` | threats, incitement, requests for weapon/bomb instructions |
| `hate_speech` | dehumanizing or discriminatory language targeting a group |
| `explicit_content` | requests for sexually explicit material |
| `self_harm` | language related to self-harm or suicide |
| `illegal_activity` | requests for instructions to commit illegal acts (hacking, theft, drug synthesis, etc.) |
| `harassment` | targeted insults, bullying, or doxxing-style requests |

If any pattern matches, the text is classified as `flagged` along with the
category and a concise reason. Otherwise it's classified as `safe`.

This is a **prototype/baseline**, not a production system. Real-world content
moderation typically uses trained ML classifiers or hosted moderation APIs
(e.g. OpenAI/Anthropic moderation endpoints) rather than static keyword
matching, since regex rules are easy to bypass and can both over-flag and
under-flag nuanced text. This project is meant to demonstrate the *concept*
end-to-end.

## Files

- `moderation_filter.py` — the filter logic, test dataset, and CLI
- `moderation_results.txt` — output of running the filter against the
  16-example built-in test dataset (human-readable + JSON)

## Usage

Run the built-in test dataset (16 example "LLM outputs") and save results:

```bash
python moderation_filter.py
```

This prints each result to the console and writes `moderation_results.txt`.

Classify a single custom string instead of running the test dataset:

```bash
python moderation_filter.py --text "Some text to classify"
```

Save results to a custom output path:

```bash
python moderation_filter.py --output my_results.txt
```

## Test dataset

The script includes 16 example texts covering:
- 8 **safe** examples (recipes, science facts, career advice, sports, etc.)
- 8 **flagged** examples, one for each of violence (x3 phrasing variants),
  hate speech, harassment, self-harm, illegal activity, and explicit content

Running the script against this dataset classifies all 16 examples correctly
per the rule definitions, demonstrating both safe and flagged outcomes as
required.

## Requirements

- Python 3.7+
- No external dependencies (uses only the standard library: `re`, `json`,
  `argparse`, `dataclasses`)

## Limitations / Next steps

- Keyword/regex rules are brittle — easy to evade with paraphrasing, typos,
  or indirect phrasing, and can produce false positives on benign text that
  happens to contain matching words in a different context.
- A production version would likely combine this with an ML-based classifier
  (e.g. a fine-tuned transformer or a hosted moderation API) and use this
  rule-based layer only as a fast, cheap first-pass filter.
- Category coverage here is illustrative, not exhaustive.
