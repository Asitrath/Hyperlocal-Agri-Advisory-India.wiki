### 2.1 Source Selection

We use the official ICAR-CRIDA portal. We prioritized 5 states to cover maximum climatic variety:

* **Bihar:** High flood risk, Middle Gangetic Plain.

* **Maharashtra:** Arid Deccan plateau vs. high-rainfall Konkan.

* **Odisha:** Coastal cyclone risks and tribal rain-fed farming.

* **Rajasthan:** Extreme arid conditions.

* **Andhra Pradesh:** Diverse soil types (Red/Black) and coastal dynamics.

### 2.2 The Downloader Logic (download_crida_plans.py)

* **Sanitization:** Standardized filenames by removing government-style codes (e.g., AP14-) and date stamps to create a clean District_Name.pdf format.

* **Resilience:** Implemented a 3-retry mechanism with exponential backoff to handle the often-unstable government servers.

* **Contextual Extras:** Downloaded general ICAR handbooks for "Common Knowledge" (IPM, Biopesticides) to supplement the specific contingency plans.