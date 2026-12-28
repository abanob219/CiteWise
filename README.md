# CiteWise — Source-grounded document intelligence

> Ask the document. See the evidence.

CiteWise is an educational, local-first question-answering prototype. It indexes a small public NYC TLC guidance collection or a user-uploaded PDF/TXT, retrieves relevant passages, and returns cited evidence. The goal is trustworthy information retrieval rather than an answer generator that guesses.

## What works

- **Retrieval:** word and character n-gram TF-IDF, cosine ranking, relevance threshold and evidence selection.
- **Ingestion:** text-based PDF or UTF-8 TXT, overlapping chunks, page-aware metadata, input size/page limits, local in-memory collections.
- **Grounded answers:** local extractive mode requires no API key. Unrelated queries abstain instead of making up an answer.
- **Optional LLM integration:** configure an OpenAI model to synthesize from retrieved evidence; the adapter validates citation IDs and falls back to extraction when generation fails. The external provider is opt-in for each answer.
- **Observability:** latency and request-mode counters, no persistent question log.
- **Quality:** repeatable tests, a small labeled evaluation set, and a GitHub Actions workflow ready to run upon push.

## Browser-only demonstration

Open `browser-demo/index.html` locally to query the public corpus or load TXT data in a self-contained JavaScript demonstration. It uses word and character TF-IDF and an evidence threshold, adapted from the Python retrieval baseline. Run `node browser-demo/test.js` to reproduce the curated test (13/13 supported top-1 and 4/4 abstentions). The browser mode has no PDF parser or live provider. The English stopword list is from scikit-learn (BSD-3-Clause); other dependencies retain their own licenses.

## Run locally

Python 3.11+ recommended. From the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 8765
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765). Try the built-in examples, then upload a non-sensitive text-based PDF or TXT. The interactive API schema is at [http://127.0.0.1:8765/docs](http://127.0.0.1:8765/docs).

Stop the process with Ctrl+C to clear all uploaded collections. On Windows, activate the environment with `.venv\Scripts\activate` instead.

### Architecture

```
Browser UI → FastAPI /api/ask → collection index
                         │
       PDF / TXT → chunks with source and page metadata
                         │
      TF-IDF (word + character n-grams) → cosine similarity
                         │
              relevance and evidence filter
                   ┌─────┴─────┐
                   │           │
              insufficient  supported
                   │           │
                 abstain     extractive answer
                               │
                            [optional LLM]
                               │
                    citation validation / fallback
                               │
                    response + citations + latency
```

The retrieval score combines word similarity (78%) and character similarity (22%). Word features retain informative terms; character features help with spelling variation. The relevance threshold is a heuristic, not a calibrated probability. A small development corpus is enough for this prototype; larger collections would require more efficient retrieval and independent evaluations.

### Optional LLM integration

The offline baseline is the default. To enable generation, install the optional SDK:

```bash
pip install -r requirements-llm.txt
export OPENAI_MODEL="your-supported-model-id"
# Set OPENAI_API_KEY in your own secure environment, never commit it.
python -m uvicorn app:app --host 127.0.0.1 --port 8765
```

When both variables are present, the UI exposes an opt-in checkbox. A selected request transmits the question and retrieved passages to the configured OpenAI account. Use only content you have permission to send; do not upload confidential or sensitive records. A live provider was not exercised in this environment. Unit tests simulate provider failures and validate the citation parser. Citation validation checks structure, not semantic entailment.

## Test and evaluate

```bash
python -m unittest discover -s tests -v
python evaluate.py
node --check static/app.js
```

The evaluation set (`data/evaluation.json`) contains labeled answerable questions and unrelated queries; it reports hit@1, recall@3, mean reciprocal rank, and unsupported-question abstention. These are development-fixture metrics, not independent real-world benchmarks. `data/evaluation_results.json` is an actual run; regenerate it after changing the corpus or retrieval code.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | Readiness and provider configuration |
| POST | /api/upload | Load one document, return collection ID |
| POST | /api/ask | Question, collection ID and optional generation flag |
| DELETE | /api/collections/{id} | Clear uploaded collection |
| GET | /api/metrics | Count requests and average latency |

## Sources and limitations

The seed dataset is a small collection of original paraphrased notes based on NYC TLC public guidance checked December 28, 2026. Each passage links to its source. This is not an official city service, legal advice, or live personal license lookup. Verify current requirements on the official websites. No private records are included. No image OCR, multi-user authentication, or production hosting is provided. The app is intentionally bound to localhost; the in-memory collections are not an access-control boundary for a shared server.

Dependencies: FastAPI, Uvicorn, scikit-learn, pypdf, python-multipart, httpx, and optionally the OpenAI SDK. See their respective licenses. This implementation is an AI-assisted portfolio prototype, not a commercial system or proof of professional experience.

## Interview discussion

- Explain the difference between retrieving evidence and generating language.
- Compare word-only vs combined word/character retrieval, and how thresholds affect abstention.
- Demonstrate a supported question, an unsupported question, a PDF page citation and document deletion.
- Explain why citation validation is necessary but not sufficient to guarantee correctness.
- Describe how you'd add independent test questions, a larger index, trace monitoring without storing sensitive text, and human review before deployment.
