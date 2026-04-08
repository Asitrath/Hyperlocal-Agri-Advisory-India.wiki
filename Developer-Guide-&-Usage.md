### 4.1 Environment Setup

* Clone the repo.

* Create a virtual environment: python -m venv venv.

* Install dependencies: pip install -r requirements.txt.

### 4.2 Running the Pipeline

* **Step 1 (Download):** python download_crida_plans.py --states Bihar,Odisha

* **Step 2 (Ingest):** python ingest_pdfs.py

     * This will create a folder named chroma_db/. Do not delete this unless you want to re-embed everything.

### 4.3 Querying the System

Use the `--query-only` flag to test the retrieval without re-processing the PDFs:

`python ingest_pdfs.py --query-only --query "What to do if it doesn't rain in June in Aurangabad?"`