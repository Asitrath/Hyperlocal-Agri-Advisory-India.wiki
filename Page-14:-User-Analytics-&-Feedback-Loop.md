
### 14.1 Overview
To move beyond automated evaluations (`run_evaluations.py`), the system includes a **Feedback Module** (`feedback.py`) that captures real-world performance metrics from actual users in the field.

### 14.2 The Feedback Database (SQLite)
The system stores data locally in `feedback.db`, ensuring user privacy while providing developers with audit trails. The database tracks:
* **User Context**: `user_id`, `language`, and `timestamp`.
* **Performance**: `latency_sec` (how fast the bot responded).
* **Groundedness**: `sources` (which ICAR-CRIDA documents were used).
* **Feature Usage**: Boolean flags for `weather_used` and `prices_used`.

### 14.3 Closing the Loop: Negative Feedback
One of the most critical features of this module is the `get_negative_feedback` function. 
* When a farmer gives a "Thumbs Down" on Telegram, the system flags that query for manual review.
* Developers use the CLI command `python feedback.py --negative` to see exactly where the RAG pipeline failed to meet user expectations.

### 14.4 Term Protection in Translation
As documented in the `translator.py` module, we maintain technical accuracy during regional translation by protecting 20+ specific agricultural terms:
* **Seed Varieties**: e.g., *Prabhat, Dhanlaxmi*.
* **Chemicals**: e.g., *Imidacloprid, Trichoderma*.
* **Schemes**: e.g., *PMFBY, PM-KISAN*.

### 14.5 Usage Stats (Dashboard)
The module provides an instant snapshot of project health:
* **Satisfaction Rate**: Calculated as `Positive / (Positive + Negative)`.
* **Language Popularity**: Tracks which regional languages are most used to prioritize future PDF ingestion for those states.