# Human Performance OS — Experimental Neural & Hardware Edition

An experimental two-part application for recording basic performance metrics, calculating a heuristic score, and presenting optional AI-generated insights through a Streamlit dashboard. The frontend also includes an optional Bluetooth Low Energy heart-rate device workflow.

## Components

- `main.py`: FastAPI service, SQLite persistence, metric scoring, JWT request handling, and optional Gemini-powered insights.
- `frontend.py`: Streamlit dashboard, API bridge, charts, historical-data display, and optional BLE scanning/heart-rate reads.
- `requirements.txt`: backend, Streamlit, analytics, AI-provider, and Bluetooth dependencies.

## Local setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to a local `.env` file and generate independent values for `SECRET_KEY` and `FERNET_KEY`. Example generators are documented in the template. The application refuses to start when either required key is missing or the Fernet key is invalid. `GEMINI_API_KEY` is optional; without it, the service uses a local fallback insight.

Run the API:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

In a second terminal:

```bash
streamlit run frontend.py
```

The dashboard expects the API at its configured local endpoint. BLE support requires a compatible adapter, operating-system permissions, and a supported heart-rate service device.

## Security remediation

The current source no longer contains the previously hard-coded Gemini, signing, or encryption values. Those values may still exist in older Git commits. **Revoke/rotate the old Gemini API key and treat the old signing/encryption values as compromised.** Removing them from the latest file does not erase Git history.

- Use a newly generated `SECRET_KEY` and a separate generated `FERNET_KEY`.
- Never commit a populated `.env`; `.gitignore` excludes it and `.env.example` contains placeholders only.
- Historical ciphertext encrypted with the old key will not be decryptable with the newly generated Fernet key. Back up and migrate any data only through an owner-controlled recovery procedure.
- Review password hashing, JWT validation, authorization, CORS, database access, and retention before storing real user records.
- Biometric and lifestyle information is sensitive personal data. Collect it only with informed consent; scores and generated insights are not medical advice.

## Project status

This remains an experimental prototype without a verified production deployment, complete automated test suite, or validated privacy/clinical assessment process.

## License

No license file is currently present.
