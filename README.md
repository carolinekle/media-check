# media-check

An NLP web app that analyzes news article language for credibility signals —
starting with toxicity and emotional manipulation detection, with propaganda
technique classification in development.

Built at the intersection of journalism and machine learning. First NLP project.

---

## Why this exists

Most toxicity classifiers are trained on social media comments and forum data.
News writing is different. Manipulation in journalism is subtler — loaded framing,
emotional escalation, and rhetorical techniques rather than outright slurs.

A model trained on Wikipedia talk pages will miss *"these radical extremists are
destroying our values"* while correctly flagging *"you're an idiot."* This project
applies NLP tooling specifically to news text and documents where off-the-shelf
models break down on the register they weren't trained for.

---

## Features

### Phase 1 (current)
- Toxicity classification via `unitary/toxic-bert`
- Confidence scoring with label output
- Paste text or extract directly from article URL

### Phase 2 (in development)
- Propaganda technique classification using the SemEval 2020 Task 11 taxonomy —
  18 named rhetorical techniques including loaded language, appeal to fear,
  false dilemma, and whataboutism
- Manual audit of toxic-bert performance against 75+ labeled news paragraphs,
  documenting where and why the model misfires on news-specific language
- Uncertainty language detection — flagging hedging phrases like *"may," "could,"*
  and *"experts say"* as a standalone credibility signal

---

## Stack

| Tool | Purpose |
|------|---------|
| `transformers` | Pre-trained NLP model inference via HuggingFace |
| `torch` | Underlying ML engine |
| `streamlit` | Web app interface and deployment |
| `newspaper4k` | Article text extraction from URLs |
| `pypdf` | PDF upload support |

---

## Model notes

`unitary/toxic-bert` was trained on Wikipedia talk page comments, not news text.
Phase 1 includes a manual audit of model outputs against hand-labeled news
paragraphs to document systematic failure modes. Fine-tuning on news-specific
data is planned for Phase 2 using the SemEval 2020 propaganda dataset.

---

## Run locally
```bash
git clone https://github.com/YOUR_USERNAME/credibility-signals
cd credibility-signals
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## Background

I'm a digital producer and Columbia CS student with a background in journalism.
This project grew out of a specific frustration: watching how language choices in
news coverage shape reader perception in ways that standard content moderation
tools aren't built to catch. The goal is to build something that reflects how
manipulation actually works in professional media contexts — not just on social
platforms.
