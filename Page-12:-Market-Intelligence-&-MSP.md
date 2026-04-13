### 12.1 Module Overview
The **Market Intelligence Module** (`mandi_prices.py`) acts as a bridge between the farmer and the **National Agriculture Market (Agmarknet)**. While the RAG context provides "How to Grow," this module answers "When and Where to Sell" by fetching real-time commodity prices from the Open Government Data (OGD) platform via the Agmarknet API.

### 12.2 Technical Architecture
The module operates through three main layers:

1.  **Normalization Layer:** Maps colloquial crop names (e.g., *pyaz, kanda, batata, dhan*) to official Agmarknet commodity names (e.g., *Onion, Potato, Rice*) to ensure high API hit rates.
2.  **API Integration Layer:** Uses the `data.gov.in` REST API to fetch the most recent records for a specific commodity-state pair.
3.  **Analysis Layer (The MSP Guardrail):** Compares the retrieved "Modal Price" (the most frequent market price) against the hardcoded **2025-26 MSP values**.



### 12.3 Minimum Support Price (MSP) Logic
The system maintains an internal database of MSP values for the **2025-26** season. This allows the AI to provide critical financial warnings directly in the chat:

* **Surplus Condition:** If `Market Price > MSP`, the AI encourages the farmer to sell in the open market to capitalize on higher rates.
* **Distress Condition:** If `Market Price < MSP`, the AI triggers a **Distress Sale Warning**. It recommends looking for government procurement centers (PACS) or considering short-term storage until prices stabilize.

**Current MSP Examples (2025-26):**
| Commodity | MSP (per Quintal) | Benchmark Category |
| :--- | :--- | :--- |
| **Paddy (Common)** | ₹2,300 | Kharif Cereals |
| **Wheat** | ₹2,425 | Rabi Cereals |
| **Moong (Whole)** | ₹8,682 | Pulses |
| **Mustard** | ₹5,950 | Oilseeds |
| **Onion/Tomato** | Market-Driven | No Government MSP |

### 12.4 RAG Context Injection
When a user asks about a crop price or selling advice, the module generates a context block that is prepended to the LLM prompt. This ensures the AI stays grounded in real-time data rather than general knowledge.

**Example Context Block:**
> `=== MANDI PRICE DATA for Wheat in Bihar ===`
> `Average modal price: Rs. 2510/quintal`
> `MSP: Rs. 2425/qtl. Market price is Rs. 85 ABOVE MSP (+4%).`
> `Mandi: Patna (Bihar): Rs. 2550/qtl [Variety: Local]`

### 12.5 Implementation Details
* **Source File:** `mandi_prices.py`
* **Data Source:** `api.data.gov.in` (Agmarknet Resource ID: `9ef84268-d588-465a-a308-a864a43d0070`).
* **Dependency:** Standard Python `urllib` and `json` (Zero external library dependencies for lightweight deployment).
* **Aliases:** Supports 50+ regional crop aliases and all major Indian states to handle local dialects.

### 12.6 Future Roadmap
1.  **Dynamic MSP Updates:** Transitioning from hardcoded dictionaries to an automated scraper for the CACP (Commission for Agricultural Costs and Prices) website.
2.  **Price Trend Visualization:** Storing historical prices in a local SQLite database to inform the farmer if the market is trending upward or downward.
3.  **Logistics Integration:** Prioritizing mandis based on the farmer's specific GPS location (via Telegram `location` sharing) to factor in transport costs.

---

### 💡 Project Impact
By integrating this module, the **Hyper-local Agri-Advisory System** now covers the full agricultural lifecycle: 
**Preparation** (ICAR PDFs) → **Monitoring** (Live Weather) → **Selling** (Mandi & MSP).