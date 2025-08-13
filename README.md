# ESG PDF Extractor — Starter Project (Beginner Friendly)

This starter helps you extract structured ESG metrics from PDF reports and save them as CSV + JSON.

## 0) Prerequisites
- Python 3.9+ installed
- On Windows, run commands in **PowerShell**; on macOS/Linux, use **Terminal**.

## 1) Create a project folder and install dependencies
```powershell
# from the folder where you downloaded this project:
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

## 2) Put your PDFs
Copy all your ESG PDFs into `data/raw/`. Example:
```
data/raw/
  ACME_2024_ESG.pdf
  Contoso_Sustainability_Report_2023.pdf
```

## 3) Run the extractor
```powershell
# Process all PDFs in data/raw and write outputs to data/out
python src/pipeline.py --input data/raw --output data/out
```
What you get:
- `data/out/metrics_extracted.csv` – one row per (metric, page)
- `data/out/<Company>_<Year>_extracted.json` – nested JSON per report in your desired format

## 4) Customize metric patterns (no coding needed)
Open `config/metrics_config.json` and edit:
- `aliases`: alternate names the report might use
- `unit_hints`: expected units (e.g., "tCO2e", "%", "MWh")
- `category`: "environmental" | "social" | "governance"
- `json_key`: where it lands in the final JSON
Add/remove aliases anytime and run again.

## 5) Tips
- Start with text-based PDFs. If a PDF is **scanned**, this simple starter might extract little text.
- If year detection fails, put the year in the filename (e.g., `Company_2024_ESG.pdf`).

## 6) Next steps (optional)
- Add OCR fallback (Tesseract + pdf2image) for scanned PDFs.
- Add an LLM-based verifier/summary after extraction.
- Build a Streamlit dashboard from the CSV.
```powershell
pip install streamlit
streamlit run dashboards/compare.py  # (create later)
```

Enjoy! ✨
