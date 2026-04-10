### 9.1 Overview
The Telegram Bot provides a mobile-first, low-bandwidth interface for farmers and field officers to interact with the RAG system. It abstracts the complexity of the Python environment and Ollama backend into a simple chat experience.

### 9.2 Technical Architecture
The bot is built using the `python-telegram-bot` library and operates asynchronously.

* **Session Management:** Uses `context.user_data` to store user-specific preferences, such as the default state filter set via the `/state` command.
* **Non-Streaming Inference:** To ensure message stability on mobile, the bot uses non-streaming responses from Ollama, delivering the final, formatted advisory in one block.
* **Typing Simulation:** Uses `send_action("typing")` to provide immediate feedback to the user while the RAG pipeline processes the query.

### 9.3 Core Commands
| Command | Action |
| :--- | :--- |
| `/start` | Displays the welcome message, usage examples, and system coverage. |
| `/weather <district>` | Triggers an immediate weather fetch for the specified district. |
| `/state <state_name>` | Sets a persistent metadata filter for that user session (e.g., Bihar). |
| `/reset` | Clears all active filters to search the entire 5-state database. |

### 9.4 Mobile-First Guardrails
To optimize for small screens and user attention:
1.  **Strict Token Limit:** The `SYSTEM_PROMPT` enforces a 300-word maximum for responses.
2.  **Score Thresholding:** Chunks with a distance score > 1.0 are rejected to prevent irrelevant "filler" advice.
3.  **Source Truncation:** Only the top 5 most relevant district sources are listed at the bottom of the message.

### 9.5 Deployment Requirements
* **Environment Variable:** `TELEGRAM_BOT_TOKEN` must be set in a `.env` file.
* **Backend:** Requires Ollama to be running locally (`ollama serve`).