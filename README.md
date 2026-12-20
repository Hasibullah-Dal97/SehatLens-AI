# SehatLens AI — Open-source MVP

Educational prototype for searching health claims against public biomedical literature and selected public-health sources, with an optional AI explanation layer.

## Features
- SehatCheck: Europe PMC + PubMed search and best-effort trusted-site search.
- Evidence cards with source links and available metadata.
- Optional AI explanation grounded in retrieved evidence.
- Search still works without an AI API.
- ReportSamajh: PDF/TXT text extraction and optional AI explanation.
- Local JSON knowledge-base viewer.

## Deploy with GitHub + Streamlit Community Cloud
1. Upload `app.py`, `requirements.txt`, and the `data/health_sources.json` file to the root of your GitHub repository. GitHub creates `data/` when the filename is `data/health_sources.json`.
2. Ensure Streamlit Community Cloud points to `app.py`.
3. Commit changes. Streamlit will rebuild the app.
4. AI is optional. If you configure it, add `AI_BASE_URL`, `AI_API_KEY`, and `AI_MODEL` in Streamlit app settings → Secrets. Never commit secrets to GitHub or share them in messages.
5. Test with fictional examples first.

## Zero-cost design
The search integrations use public endpoints and open-source libraries without a mandatory paid API key. Public services can impose rate limits, change availability, or have fair-use requirements. Streamlit Community Cloud has a free tier, not a guarantee of unlimited compute. AI explanations are optional and may require a separately available free/local model; no paid AI provider is required for search.

## Important limitations
- PubMed search results here provide metadata; the app does not fetch every abstract or full text from PubMed.
- Europe PMC may provide abstracts, not necessarily full text.
- Trusted-site search uses a third-party search library and may be rate-limited or unavailable.
- Search-result snippets are not complete evidence reviews.
- The assessment is not a validated clinical fact-checking system. A human should review the original sources.
- OCR for scanned PDFs is not included.
- Knowledge-base viewing is read-only; commit JSON edits to GitHub to persist them.

## Safety
Educational use only. No diagnosis, treatment recommendations, or prescribing. Use fictional reports in demonstrations. Do not upload identifiable patient information.

## License
MIT License. Add a LICENSE file with the standard MIT text before public release, and review source/data terms separately.
