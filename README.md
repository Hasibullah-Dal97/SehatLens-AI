# SehatLens AI — UI & Accuracy Upgrade

## Included
- Sidebar navigation and responsive Streamlit UI
- CSS motion effects with reduced-motion support
- English, Urdu and Sindhi explanation language selector
- SehatCheck search across PubMed, Europe PMC, selected trusted websites and local reviewed JSON entries
- Relevance screening before sources are shown to the AI
- Evidence-grounded AI prompt with conservative insufficient-evidence handling
- ReportSamajh PDF/TXT text extraction and explanation

## Deploy
1. Replace the repository's `app.py` with this file.
2. Replace `requirements.txt`.
3. Keep your existing `data/health_sources.json` file and other project files.
4. Commit changes to GitHub. Streamlit Community Cloud should rebuild automatically.

## Optional AI settings
Set `AI_BASE_URL`, `AI_API_KEY`, and `AI_MODEL` in Streamlit Secrets. Never commit secrets.
Search can run without AI settings; AI explanations require a configured compatible service.

## Important limitations
- Relevance scoring is a lightweight keyword screen, not semantic retrieval or evidence-quality grading.
- PubMed search currently displays bibliographic records; Europe PMC may return abstracts.
- Trusted-site results are search snippets, not full-page reviews.
- The system cannot guarantee zero hallucinations. Users should open and inspect original sources.
- This is an educational prototype, not a clinical tool.
