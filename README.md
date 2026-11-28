# Human Performance OS — Experimental Neural & Hardware Edition

An experimental two-part application for recording basic performance metrics, calculating a heuristic score, and presenting AI-generated insights through a Streamlit dashboard. The frontend also contains an optional Bluetooth Low Energy heart-rate device workflow.

## Components

- `main.py`: FastAPI service, SQLite persistence, metric scoring, JWT-based request handling, and an optional Gemini-powered insight generator.
- `frontend.py`: Streamlit dashboard, API bridge, charts, historical-data display, and optional BLE scanning/heart-rate reads.
- `requirements.txt`: backend, Streamlit, analytics, AI-provider, and Bluetooth dependencies.

## Metric inputs

The API schema currently accepts heart rate, step count, screen time, and sleep duration. A local heuristic produces a bounded performance score; the AI component generates a short explanatory insight from the metrics and a small amount of recent history.

## Local development

Install dependencies in a dedicated virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the API:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

In a second terminal, run the dashboard:

```bash
streamlit run frontend.py
```

The dashboard expects the API at its configured local endpoint. Update that setting if the backend runs elsewhere. BLE support requires a compatible adapter, operating-system permissions, and a supported heart-rate service device.

## Critical security notice

**Do not deploy this repository or connect real user accounts in its current state.** The current source contains hard-coded credential material, including an AI-provider key and signing/encryption secrets. Revoke and rotate any exposed credentials immediately, remove them from source and repository history through a deliberate secret-remediation process, and move replacements to a secret manager or environment variables. Do not copy credential values into this README or issues.

The password hashing and token design also require independent security review. Biometric and lifestyle data are sensitive personal information: collect only with informed consent, apply retention controls, and avoid treating the score or generated text as medical advice.

## Project status

This is an experimental prototype. It has no verified production deployment, no complete test suite, and no validated privacy or clinical assessment process.

## License

No license file is currently present.
