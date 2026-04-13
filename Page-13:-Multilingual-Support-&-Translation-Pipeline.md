### 13.1 Overview
To bridge the gap between technical agricultural research (often documented in English) and the needs of Indian farmers (who speak diverse regional languages), we have implemented a **"Translation Sandwich"** architecture. This module ensures that the RAG pipeline can process queries in 10+ Indian languages without requiring translated source documents.

### 13.2 The "Translation Sandwich" Workflow
The pipeline operates in three distinct phases for every user interaction:

1.  **Language Detection:** The system uses script-based heuristics (Regex) and the `deep-translator` library to detect the incoming query's language (e.g., Devanagari script for Hindi, Gurmukhi for Punjabi).
2.  **Inbound Translation:** The regional query is translated into English. This allows the RAG engine to perform a similarity search against the English ICAR-CRIDA district contingency plans.
3.  **Outbound Translation:** The English-generated advisory is translated back into the user's detected language before being delivered via the Telegram bot interface.



### 13.3 Technical Implementation
* **Module:** `translator.py`
* **Backend:** `deep-translator` (Google Translate engine)
* **Supported Languages:** Hindi (`hi`), Bengali (`bn`), Tamil (`ta`), Telugu (`te`), Marathi (`mr`), Gujarati (`gu`), Kannada (`kn`), Malayalam (`ml`), Punjabi (`pa`), Odia (`or`).

### 13.4 Agricultural Term Preservation
A critical challenge in automated translation is the corruption of technical terms (e.g., translating a specific seed variety name like *"Prabhat"* into the generic word for *"Morning"*). 

To solve this, the module implements a **Term Protection Layer**:
* A list of `PRESERVE_TERMS` (Chemicals like *Imidacloprid*, Schemes like *PM-KISAN*, and ICAR specific labels) is maintained.
* Before translation, these terms are replaced with unique placeholders (e.g., `XAGRI0X`).
* After translation, the placeholders are swapped back to ensure technical accuracy in the final regional output.

### 13.5 Example Transformations
| User Language | Query (Input) | English (Internal RAG) | Response (Output) |
| :--- | :--- | :--- | :--- |
| **Hindi** | पटना में सूखा पड़ रहा है... | "Drought in Patna..." | [Advisory in Hindi] |
| **Punjabi** | ਮੇਰੀ ਕਣਕ ਦੀ ਫਸਲ... | "My wheat crop..." | [Advisory in Punjabi] |
| **Odia** | ମୋ ଧାନ ଫସଲରେ... | "In my rice crop..." | [Advisory in Odia] |

### 13.6 Limitations & Future Improvements
* **Character Limits:** The module automatically handles text splitting for responses longer than 4500 characters to comply with API limits.
* **Dialect Nuance:** While accurate for general advice, the system may struggle with highly localized agricultural slang not present in standard translation dictionaries.
* **Future Goal:** Implement a local translation model (like **SeamlessM4T**) to remove dependency on external web engines.

---

### 💡 Integration Tip for `query_rag.py`
To activate this, wrap your `ask()` function:
```python
from translator import translate_query, translate_response

# 1. Translate Query
eng_query, user_lang = translate_query(user_input)

# 2. Run RAG (already in English)
eng_response = get_rag_response(eng_query)

# 3. Translate back
final_output = translate_response(eng_response, user_lang)