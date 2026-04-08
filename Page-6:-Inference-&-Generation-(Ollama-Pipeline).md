### Technical Architecture

* LLM: Mistral (via Ollama).

* Prompt Engineering: Implemented a "System Prompt" that enforces persona (Agricultural Expert) and constraints (Answer only from context).

* Response Mode: Streaming enabled for real-time user feedback.

* Low Temperature (0.3): Set to prioritize factual accuracy over creativity, which is vital for agricultural dosages and crop varieties.

### Query Logic

* Context Formatting: Documents are stripped of their internal prefixes and formatted as a structured list for the LLM.

* Source Attribution: The system explicitly lists the State and District after every answer to ensure the farmer knows the advice is hyper-local.