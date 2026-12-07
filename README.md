# Inclination Score

**Reading a sales conversation one message at a time and estimating, after every message, how
likely the customer is to buy.**

A sales team has more open conversations than it can follow up on. Inclination Score turns each
conversation into a probability curve, finds the **turning points** where interest rises or
falls, explains what was said there, and summarizes across many conversations which sales moves
tend to come before a rise or a drop. The results are shown in a web workspace built for a
sales manager.

## What it does

- **Per-message purchase score:** `P(customer buys | turns 0..k)`, computed only from what has
  been said so far, with no peeking at later turns or the outcome.
- **Turning points and explanations:** sharp moves in the curve, the message that caused them,
  and the cues behind them.
- **Lead ranking:** a ranked board of conversations (Hot, Rising, Stalled, Cooling) so reps know
  whom to contact first.
- **Script insights:** which agent moves are followed by score gains or losses, with 95%
  confidence intervals.
- **Analyze:** upload one chat or a file with up to 300 chats (CSV, JSON or plain text) and get
  scores, turning points, a ranked lead list with CSV export, and script insights.
- **Live mode:** transcribes a call from the microphone or a shared browser tab with a local
  Whisper model, updates the score as the call goes on, and suggests the next move from a
  data-driven playbook. No LLM is involved.

## Models and results

| model | approach |
|---|---|
| **v1** | Logistic regression on rule-based sales cues and TF-IDF features |
| **v3** | Fine-tuned `distilroberta-base` on conversation prefixes (fits a 4 GB GPU) |

Every conversation is cut into prefixes (turns 0..0, 0..1, ...), each labeled with the
conversation's final outcome and weighted so that long conversations don't dominate training.
Scores are calibrated on the validation split.

Test ROC AUC, final-turn score:

| dataset | conversations | v1 | v3 |
|---|---|---|---|
| CraigslistBargains (real price negotiations) | 6,331 | 0.827 | **0.908** |
| Persuasion for Good (real charity persuasion) | 1,017 | **0.616** | 0.609 |
| SaaS Sales Conversations (synthetic) | 20,000 | **0.778** | 0.599 |

The top 10 ranked test leads converted at 98–100% on Craigslist and SaaS, against base rates of
77% and 50%. The full evaluation, covering early prediction, calibration, agreement with human
and LLM annotators, and the limitations, is in
[inclination_score/eval/report.md](inclination_score/eval/report.md).

**Honest summary:** the score is useful for ranking leads at the end of a conversation, but it is
not yet reliable as a turn-by-turn reading. There is no public dataset of real sales chats with
purchase labels, so the project uses proxy datasets.

## Tech stack

- **ML and NLP:** Python, scikit-learn, PyTorch, Hugging Face Transformers, Whisper (speech to
  text)
- **Backend:** FastAPI, plus a Streamlit dashboard for analysis
- **Frontend:** React, Vite, Tailwind CSS, Recharts
- **Testing:** pytest (142 tests)

## Repository layout

```
inclination_score/   data loaders, cue extraction, training, scoring, evaluation, FastAPI server, tests
web/                 React sales workspace (Overview, Leads, Conversation, Insights, Analyze, Live)
SETUP.md             step-by-step setup, from clone to the running web app
```

Start with [inclination_score/PROJECT_EXPLAINER.md](inclination_score/PROJECT_EXPLAINER.md) for a
plain-language walkthrough of the design decisions.

## Running it

See [SETUP.md](SETUP.md) for the full setup. In short:

```powershell
cd inclination_score; .\make.ps1 setup; .\make.ps1 api   # FastAPI on :8000
cd web; npm install; npm run dev                         # http://localhost:5173
```

The CraigslistBargains files have to be saved by hand from CodaLab (see
[inclination_score/data/README.md](inclination_score/data/README.md)). Trained models are not
included in the repository; `make all` rebuilds the v1 model and evaluation in about 10 minutes
on a CPU.
