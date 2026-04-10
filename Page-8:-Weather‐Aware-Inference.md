### 8.1 Overview

"Weather-Aware Inference" is the process of injecting real-time meteorological data into the RAG (Retrieval-Augmented Generation) prompt. This allows the LLM to synthesize historical ICAR-CRIDA contingency plans with the ground reality of the current hour.

### 8.2 Technical Implementation

The system utilizes a custom `weather.py` module to bridge the gap between user queries and live atmospheric data.

* **Data Source:** Integration with the Open-Meteo API, fetching current conditions and 7-day forecasts without requiring an API key.

* **Coordinate Mapping:** A comprehensive dictionary of 100+ district headquarters across Bihar, Odisha, Maharashtra, Rajasthan, and Andhra Pradesh maps district names to precise Latitude/Longitude coordinates.

* **Inference Logic:** When a district is detected in a query, the system fetches weather data and injects a "Weather Context" block above the document context.

### 8.3 Advanced Agricultural Analytics

The system does not just report the weather; it analyzes it for agricultural impact:

* **Rainfall Deficit/Surplus:** Compares 7-day rainfall totals against IMD Long-Period Averages (LPA) to flag severe droughts or waterlogging risks.

* **Evapotranspiration (ET0):** Calculates daily ET0 values to advise on water demand (Low, Moderate, or High).

* **WMO Code Interpretation:** Translates technical WMO weather codes into human-readable descriptions (e.g., "Violent rain showers") for better farmer communication.

### 8.4 The "Weather Priority" Prompting

The `SYSTEM_PROMPT` in `query_rag.py` has been updated with a specific instruction set for weather handling:

 _"If REAL-TIME WEATHER data is provided, use it to make your advice more specific. For example, if rainfall is in deficit, prioritize drought contingency advice. If excess rain is reported, focus on waterlogging and flood measures."_

### 8.5 User Commands

In Interactive Mode, users can control weather awareness using the following commands:

* `/weather <district>`: Fetch a weather report for a specific district immediately.

* `/noweather`: Toggle the weather API off for general queries.

* `/weather on`: Re-enable real-time data injection.

***

Maintenance Note

When adding new states to the project, the `DISTRICT_COORDS` dictionary in `weather.py` must be updated with the Latitude and Longitude of the new district headquarters to maintain functionality.