# Indhu Research Workspace

A single-file Streamlit RAG workspace for indexing documents, retrieving relevant passages, and answering questions with Gemini or a local extractive fallback.

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

Add a Gemini API key in **Model**, or configure it as a Streamlit secret. For local secrets, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and replace the placeholder value.

## Deploy with Streamlit Community Cloud

1. Push this project to a GitHub repository that your Streamlit account can access.
2. In Streamlit Community Cloud, create an app from that repository and select `app.py` as the entry point.
3. In the app's **Advanced settings → Secrets**, add:

   ```toml
   GEMINI_API_KEY = "your-real-key"
   ```

4. Deploy. Community Cloud installs the packages listed in `requirements.txt`.

Do not commit `.streamlit/secrets.toml`; it is ignored by `.gitignore`. Configure the real key in Streamlit Cloud's secrets settings instead.

## Data and access

The app has no sign-in or user access control. Anyone with access to the deployed app can open it and upload documents. Documents and conversation are held in the running Streamlit session and are not written to the repository by the app. Do not deploy confidential documents without adding an appropriate access-control layer.
