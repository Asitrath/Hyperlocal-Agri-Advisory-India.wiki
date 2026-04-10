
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

****Note on Data Persistence:**** The chroma_db/ directory is excluded from version control to keep the repository lightweight. New contributors must run python ingest_pdfs.py after downloading the source PDFs to generate their own local vector store.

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

### 4.4 Troubleshooting

**ModuleNotFoundError:** Ensure you have activated the `venv` and run `pip install -r requirements.txt`.

**PDF Load Errors:** Some government PDFs are corrupt or scanned images. These will be skipped by the pipeline and logged as `failed` in the console output.

**ChromaDB Errors:** If the database becomes corrupted, delete the `./chroma_db/` folder and run `python ingest_pdfs.py` again.

### 4.5 System Requirements (LLM Backend)

 [!IMPORTANT]
 This project uses Ollama to run the Mistral LLM locally. This ensures your data stays private and the system works without expensive API keys.

**Prerequisites:**

1. **Install Ollama:** Download and install for your OS from [ollama.com](https://ollama.com/).

1. **Download the Model:** Once installed, open your terminal and run:

    `ollama pull mistral`

3. **Start the Service:** Ensure the Ollama service is running in the background. By default, it listens at http://localhost:11434.

**Hardware Recommendations:**

* **RAM:** Minimum 8GB (16GB recommended for smooth inference).

* **GPU:** Optional but recommended. The system defaults to CPU, but Ollama will automatically use an NVIDIA or Apple Silicon GPU if available to speed up response times.

### 4.6 Offline RAG & Legacy Support

As of version 0.4.0, the primary query pipeline includes real-time weather integration. For environments with limited or no internet connectivity, a static version is maintained.

* **Script:** `query_rag_v1_static.py`

* **Use Case:** Use this script for Offline RAG operations where the Open-Meteo API cannot be reached.

* **Functionality:** This version performs standard retrieval from the local ChromaDB without attempting to fetch live weather data.

* **Limitation:** Advice will be based solely on historical ICAR-CRIDA documents and will not reflect current environmental conditions.

### 4.7 Automated Evaluation & Testing
To maintain high accuracy in agricultural advisories, the system includes an automated evaluation suite.

**Running the Test Suite**


Before submitting a Pull Request, developers should run the regression tests:
```bash
python run_evaluations.py
