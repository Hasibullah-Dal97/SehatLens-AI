# SehatLens AI — beginner starter project

SehatLens AI is a Streamlit prototype with two educational modules:

- **ReportSamajh:** extracts selectable text from PDFs or accepts pasted laboratory-report text, then asks an AI service to explain it in plain language.
- **SehatCheck:** retrieves matching excerpts from a small local, human-reviewed source list and asks an AI service to compare a claim with those excerpts.

## Important limitations

- This is a hackathon prototype, not a medical device or clinical decision-support system.
- It does not diagnose, prescribe, or recommend treatment.
- It does not perform OCR on scanned PDFs or images. Paste the text manually for this first version.
- SehatCheck is only as reliable as the source excerpts that your team has reviewed and added.
- Do not use real patient data. Use fictional examples.
- Report text is sent to the configured AI provider. Check its privacy and data-retention terms before using any sensitive information.
- Never put API keys in `app.py`, GitHub, screenshots, or public messages.

## 1. Install the tools

You need:
1. Python 3.10 or newer
2. VS Code (or another text editor)
3. A terminal / command prompt
4. A provider-authorized API key for an OpenAI-compatible chat-completions endpoint

Provider eligibility and account rules apply. Do not use an account or API key unless you are authorized to do so.

## 2. Open the project folder

Extract the ZIP file. Open the `sehatlens_ai_starter` folder in VS Code.

## 3. Create a virtual environment

### Windows
```bash
py -m venv .venv
.venv\Scripts\activate
```

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 4. Install the libraries

```bash
pip install -r requirements.txt
```

## 5. Add your private API settings

Create a file named `.streamlit/secrets.toml` (copy the structure from `secrets.toml.example`).

It must contain:

```toml
AI_BASE_URL = "https://YOUR-AUTHORIZED-PROVIDER/v1"
AI_API_KEY = "YOUR_PRIVATE_API_KEY"
AI_MODEL = "YOUR_AVAILABLE_MODEL_NAME"
```

Replace the three example values with details from an AI provider account that you are authorized to use. The base URL should be the provider's OpenAI-compatible API base URL ending in `/v1` if that is what its documentation specifies.

**Never commit `secrets.toml` to GitHub.** The `.gitignore` file excludes it.

## 6. Run the app

```bash
streamlit run app.py
```

A browser tab should open. If it does not, copy the local URL shown in the terminal into your browser.

## 7. Test with fictional data first

- Open `ReportSamajh`.
- Upload `data/sample_report.txt` only after renaming/copying it as a `.txt` file is not supported by the PDF uploader; instead paste its contents into the text area.
- Or paste the sample text directly.
- Open `SehatCheck`.
- Try a claim only after adding relevant, reviewed source excerpts to `data/health_sources.json`.

The initial source file intentionally contains no ready-made medical evidence. Your team must add short excerpts copied or summarized from sources you have checked, preserving each source's official URL and date. Do not let the model invent a reference.

## 8. Add trusted sources

Open `data/health_sources.json`. Each entry needs:
- `title`
- `organization`
- `url`
- `topics` (a list of keywords)
- `excerpt` (a short excerpt or faithful summary your team has checked)
- `checked_date`

Only add content that your team has actually reviewed. Include the date you checked it. For the hackathon, start with 5–10 sources on a narrow set of topics rather than trying to cover all medicine.

## 9. Publish on GitHub safely

1. Create a GitHub repository, for example `sehatlens-ai`.
2. Upload the project files.
3. Confirm `.streamlit/secrets.toml` is NOT in the repository.
4. Confirm no real API key appears in any file, commit, screenshot or README.
5. Keep `secrets.toml.example` as a placeholder-only template.

## 10. Deploy on Streamlit Community Cloud

1. Sign in to Streamlit Community Cloud using your GitHub account.
2. Choose **Create app** and select your repository.
3. Set the main file path to `app.py`.
4. In the app's **Advanced settings / Secrets** area, add the same three settings in TOML format:

```toml
AI_BASE_URL = "https://YOUR-AUTHORIZED-PROVIDER/v1"
AI_API_KEY = "YOUR_PRIVATE_API_KEY"
AI_MODEL = "YOUR_AVAILABLE_MODEL_NAME"
```

5. Deploy the app.
6. Test both modules with fictional data.

## Troubleshooting

- **AI settings are missing:** Check that all three names are spelled exactly as shown.
- **HTTP 401 / 403:** Check provider authorization, key validity and account permissions. Do not paste the key into chat or screenshots.
- **HTTP 404:** Check the provider's documented base URL and model endpoint.
- **Model not found:** Check the exact model identifier in your provider dashboard.
- **PDF has no text:** It may be scanned. This version does not include OCR; paste the text manually.
- **No sources found in SehatCheck:** Add relevant reviewed excerpts to `data/health_sources.json`. Without evidence, the app should not claim a verdict.

## Next improvements (after the first demo works)

1. OCR for scanned images, with human review of extracted values.
2. Stronger source retrieval (embeddings / vector search).
3. Structured JSON output validation.
4. Authentication and per-user data isolation, if truly needed.
5. Audit logging that excludes patient identifiers and report contents.
6. A privacy and security review before any real-world pilot.
