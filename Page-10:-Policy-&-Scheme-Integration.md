### 10.1 Overview
Beyond weather and soil, financial resilience is key to Indian agriculture. This module integrates national policy documents into the RAG pipeline to provide farmers with instructions on insurance (PMFBY), income support (PM-KISAN), and infrastructure funding (RKVY).

### 10.2 Ingestion Schema
Scheme documents are stored in the `crida_plans/_schemes/` directory. During ingestion, they are standardized with the following metadata:
* **State/District:** Set to `All India` to ensure they are accessible regardless of the user's local filter.
* **Doc_type:** Labeled as `scheme`.
* **Scheme Tag:** Specific tags like `PMFBY` or `PM-KISAN` are automatically extracted from filenames to maintain a clean database index.

### 10.3 Key Information Pillars
The system is now optimized to answer:
1. **Premium Calculations:** Standardized rates for Kharif (2%), Rabi (1.5%), and Commercial crops (5%).
2. **Portal Navigation:** User-friendly guides for navigating official government portals.
3. **Troubleshooting:** Specialized instructions for Aadhaar authentication failures and record correction.

### 10.4 User Impact
By combining **Weather Context** with **Scheme Data**, the bot can now provide "Decision Intelligence." 
* *Scenario:* If the weather module detects a drought, the user can immediately ask "How does insurance work?" and the bot will pull the PMFBY guidelines to help them prepare for a claim.