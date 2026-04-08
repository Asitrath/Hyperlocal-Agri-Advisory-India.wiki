
This guide provides the exact steps required to set up the environment and run the Hyper-local Agricultural Advisory System.

---

### 4.1 Environment Setup
To ensure a clean and reproducible development environment, follow these steps:

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/yourusername/Hyperlocal-Agri-Advisory.git](https://github.com/yourusername/Hyperlocal-Agri-Advisory.git)
   cd Hyperlocal-Agri-Advisory

* Create a virtual environment: `python -m venv venv.`

* Install dependencies: `pip install -r requirements.txt.`

### 4.2 Running the Pipeline
The system follows a two-stage process: Acquisition and Vectorization.

* **Step 1 (Download):** Run the downloader to fetch PDFs from the ICAR-CRIDA servers.

    `python download_crida_plans.py --states Bihar,Odisha`

    Output: PDFs will be stored in ./crida_plans/{State_Name}/.

* **Step 2 (Ingest):** Process the PDFs into the ChromaDB vector store.

    `python ingest_pdfs.py`
    
    [!IMPORTANT]
This step creates a ./chroma_db/ directory. This is your "Persistent Memory." Do not delete this folder unless you need to wipe the database and re-embed all documents from scratch (e.g., after changing the embedding model).

### 4.3 Querying the System

Use the `--query-only` flag to test the retrieval without re-processing the PDFs:

`python ingest_pdfs.py --query-only --query "What to do if it doesn't rain in June in Aurangabad?"`

**Common Query Examples:**

    _Bihar:_ --query "Delayed monsoon rice varieties in Patna"

    _General:_ --query "How to manage whitefly in vegetables"
