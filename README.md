# SWYNEX AI Problem Design

**Task 1 – SWYNEX AI Internship**
**Author:** Oviya
**Use case:** Symptom Recognition from Patient Sentences (Text Classification)

---

## 1. Problem Statement

When a person describes how they feel in everyday language, the words rarely match medical terms exactly. For example:

- "I feel very hot" → *fever*
- "my head hurts" → *headache*
- "I keep coughing at night" → *cough*

A rule-based program that only matches exact symptom names (such as "fever") misses most of these phrasings. This project defines an AI problem: **automatically identify which symptom(s) a person is describing from one short, natural-language sentence.**

This is a narrow **text classification** problem. It does **not** diagnose disease or prescribe treatment. It only maps a sentence to a symptom label from a fixed list, which a later step can use to ask relevant follow-up questions.

## 2. Target User

| Item | Description |
|---|---|
| Primary user | A patient (or any person) describing how they feel in a simple voice or text consultation |
| Secondary user | A clinic front-desk or health-information app that wants to collect symptoms before a doctor visit |
| User need | Be understood without having to know medical terms or exact keywords |
| Input | One short sentence (typed, or converted from speech to text) |
| Output | The most likely symptom label(s) from a fixed list of 35 symptoms, with a confidence score |

## 3. Why AI Is Needed

- Exact keyword matching fails on paraphrases ("I feel very hot"), slang and spelling mistakes ("hedache").
- Speech-to-text often mishears words, so the input is noisy.
- The same symptom can be described in many different ways, and a fixed list of rules does not scale.

A text classifier (with NLP preprocessing) can learn from examples and handle this variation better than hard-coded rules.

## 4. Data Source

| Item | Description |
|---|---|
| Symptom list | `medical_knowledge.json`, a hand-built file of 35 common symptoms (e.g. fever, headache, cough). Each has keywords, follow-up questions and general-care notes |
| Training sentences | Short patient-style sentences written by me, about 8–10 per symptom (about 300 sentences in total), based on the keywords and on common ways people describe each symptom |
| Extra variation | Sentences with typos and speech-to-text style errors added on purpose |
| Test set | About 20% of the sentences, kept aside and never used for training |
| Personal data | **None.** All sentences are synthetic or written by me; no real patient records are used |

Format of the dataset (CSV):

```
text,label
"I feel very hot and sweaty",fever
"my head hurts",headache
"I keep coughing at night",cough
```

## 5. Approach (High Level)

1. **Clean the text:** lowercase, remove punctuation, remove stop words, lemmatize (NLTK).
2. **Match using keywords + fuzzy matching:** a baseline using RapidFuzz to tolerate typos.
3. **Machine-learning classifier:** convert text to TF-IDF features and train a simple model (e.g. Logistic Regression). Optionally compare with a sentence-embedding or API-based model in the next task.
4. **Return** the top 1–3 symptom labels with confidence scores. If confidence is low, ask the user to rephrase.

The baseline in step 2 is the model to beat. The goal of the AI model is to do better on sentences that the keyword approach misses.

## 6. Constraints

| Type | Constraint |
|---|---|
| Scope | Only the 35 symptoms in the list; anything else is "unknown" |
| Safety | The system is an **information and symptom-collection aid only**. It gives no diagnosis and no medicine advice. Output is shown with a "consult a doctor" notice |
| Data size | Small dataset (about 300 sentences), so a simple model is preferred over a large neural network |
| Language | English only |
| Noise | Must tolerate typos and speech-recognition errors |
| Speed | Should respond in under 1 second on a normal laptop |
| Cost and tools | Free tools only: Python 3.12, NLTK, RapidFuzz, scikit-learn |
| Privacy | No real patient data is stored or used |

## 7. Evaluation Approach

**Test data:** the 20% held-out sentences, plus a separate small set of about 30 "hard" sentences (typos, indirect wording, two symptoms in one sentence).

| Metric | What it tells us | Target |
|---|---|---|
| Accuracy | Share of sentences labelled correctly | ≥ 85% |
| Macro F1-score | Quality across all symptoms, not just common ones | ≥ 0.80 |
| Top-3 accuracy | Whether the correct symptom is in the 3 best guesses | ≥ 95% |
| Baseline comparison | Keyword + fuzzy matching vs the ML model on the same test set | ML model should beat the baseline |
| Confusion matrix | Which symptoms get mixed up (e.g. cold vs cough) | Review manually |
| Low-confidence rate | How often the system says "unknown" | Not above 10% on normal sentences |

**Error analysis:** list the wrongly classified sentences, find the pattern (for example, missing keywords or similar symptoms), then add training sentences or keywords and re-test.

**Success means:** the system understands natural phrasings that exact keyword matching cannot, and stays safe by returning "unknown" instead of guessing when it is unsure.

## 8. Risks and Limitations

- Synthetic training sentences may not cover how real people speak.
- Similar symptoms (for example cold, cough and sore throat) can be confused.
- Speech-to-text errors may change the meaning of a sentence.
- A wrong symptom label could lead to irrelevant follow-up questions, so low-confidence results must ask the user to repeat instead of guessing.

## 9. Plan for the Next Tasks

| Task | Plan |
|---|---|
| Task 2 – Model or API Integration | Train the TF-IDF classifier and compare it with an embedding or API-based model |
| Task 3 – Intelligent Feature | Add the confidence score and the "ask the user to rephrase" fallback |
| Task 4 – Final AI Application | Combine voice input, symptom recognition and follow-up questions in one working app |

---

*Prepared for the SWYNEX AI Internship, Task 1: AI Problem Design.*
