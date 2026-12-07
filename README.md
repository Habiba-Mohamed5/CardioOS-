# CardioOS

A clinical decision-support system for hypertension and cardiometabolic care. It answers treatment questions from published guidelines and shows the exact document, section and page behind every answer, so a clinician can check the source instead of trusting a chatbot.

Built for the **AI Clinical Decision Support Lite Hackathon**. The hackathon supplied a Day-1 RAG starter kit; this repository is what I turned it into: a full application with a doctor console, a patient app, an evaluation harness and a safety layer.

## What it does

- **Guideline answers with citations.** Ask a treatment question and CardioOS retrieves the matching passages from WHO, AHA and NICE guidelines and answers with the document, section and page for each claim.
- **Doctor console.** Patient list, per-patient chat, AI summary, report review, notes, audit log and a benchmarking view that scores the assistant against a question set.
- **Patient app.** Daily vitals, symptom journal, medication notes, guideline consultation and a photo-to-analysis flow.
- **Image analysis.** Upload a photo (for example a medication box or a lab printout) and Gemini reads it and returns structured findings.
- **Safety layer.** A JSON Schema for every answer, refusal test cases for off-topic and unsafe prompts, and a retrieval evaluation that reports precision against a known-answer set.
- **Bilingual UI.** The React front end is built for Arabic-speaking clinicians and patients, with RTL layout.

## Architecture

| Layer | What is there |
| --- | --- |
| Retrieval | Chroma vector store, FastEmbed multilingual embeddings (runs locally, no API key), configurable chunking in `custom_chunking.py` |
| Generation | Gemini through LangChain (`langchain-google-genai`), optional OpenAI models |
| API | FastAPI (`api.py`), 18 endpoints covering doctor, patient, reports, audit log and evaluation |
| Apps | Streamlit multi-page app (`main.py` + `pages/doctor_app.py`, `pages/patient_app.py`) and a React + Vite front end (`frontend/`) |
| Data | WHO Hypertension 2021, AHA Heart Failure 2022, NICE Hypertension 2026 and NICE Type 2 Diabetes NG28, plus a lifestyle notes file |
| Evaluation | `notebooks/Day1`-`Day4` (ingestion, retrieval tuning, grounded generation, safety), `evaluate_rag.py`, `evaluate_rag_v2.py`, `test_refusals.py` |

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add GEMINI_API_KEY or OPENAI_API_KEY
python ingest.py              # builds the Chroma index from data/*.pdf
uvicorn api:app --reload      # FastAPI on :8000
streamlit run main.py         # Streamlit console
```

React front end:

```bash
cd frontend
npm install
npm run dev
```

## Configuration

`config.py` holds every knob in one place: chunk size and overlap, embedding provider (`local` by default so it runs free, or `openai`), top-k retrieval and the chat model. `EMBEDDING_PROVIDER=openai` plus an API key switches the whole pipeline over.

## Evaluation

`evaluate_rag_v2.py` runs a fixed set of questions against the indexed guidelines and checks whether the expected document and page appear in the top-k results, so a change to chunking or embeddings can be measured instead of guessed. `test_refusals.py` and `eval/Day3_Refusal_Test_Cases.csv` cover the cases where the assistant must refuse: personal medical advice, off-topic questions, prompt injection and mixed cases.

## Notes

- The app ships with demo patients only. Patient records created at runtime are written to `shared_data/`, which is gitignored and never committed.
- API keys are read from `.env` and never committed.
- Guideline PDFs are included under their publishers' licences (WHO CC BY-NC-SA 3.0 IGO); they are not my work.

## Stack

Python, FastAPI, LangChain, Chroma, FastEmbed, Gemini, OpenAI, Streamlit, React, Vite, Tailwind CSS, framer-motion.
