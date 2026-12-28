# Maintenance Knowledge Agent – project rules for the coding assistant

## Goal

Read OEM manuals from `users/<name>/oem_documents/` and produce one Excel workbook:
- Equipment Tree
- Basic Condition
- Optimal Condition
- Failure Modes
- AM (CLITA) checklist
- PM checklist
- CBM checklist

Follow JIPM/TPM rules in `knowledge/`. The workflow is a LangGraph `StateGraph`.

## Rules for building

- Use Python 3.12, the `.venv` virtual environment, and packages in `requirements.txt`.
- Never write secrets in code. Read secrets from `.env` through `settings.py`.
- Only `llm.py` creates or calls the AI model (via LangChain `init_chat_model`).
- Every AI result must be validated with the Pydantic models in `schemas.py`.
- Every generated fact carries source document and page number.
- Graph state lives in `state.py`; nodes are plain functions returning dictionaries.
- Nodes must not do side effects before an `interrupt()` call.
- Write a pytest test for each module; run tests before saying done.
- Make small changes; after each working stage, remind me to git commit.
- Explain in simple words; I am a beginner.

## Commands

- Tests: `pytest`
- Run API: `uvicorn maintenance_agent.api:app --reload --app-dir src`
- Run worker: `python -m maintenance_agent.queue_worker`
- Run UI: `streamlit run src/maintenance_agent/ui.py`
