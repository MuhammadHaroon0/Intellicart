

# AI Shopping Assistant Chatbot

An AI-powered shopping assistant chatbot for a retail store that helps users explore products, check current sales, and answer store-related queries. Built with **LangChain**, this chatbot supports **multiple LLMs** and maintains **conversation history per model**.

---

## Features

* **Real-time Sale Updates**: Informs users about current store sales and discounts.
* **Product Queries**: Handles questions about specific items like hats, shoes, or accessories.
* **Multi-Model Support**: Uses multiple LLMs for responses including:

  * GPT
  * Claude
  * LLaMA
  * Gemini
* **Conversation History**: Tracks history for each model separately to provide context-aware responses.
* **LangChain Integration**: Provides structured AI conversation pipelines.

---

## Tech Stack

* **Python**
* **LangChain** – For orchestrating AI conversations.
* **OpenAI GPT API** (and other APIs for Claude, LLaMA, Gemini)


---

## Installation

1. Clone the repository:

```bash
git clone <repo-url>
cd <repo-folder>
```

2. Create a virtual environment and activate it:

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Set up API keys for the LLMs you want to use:

```bash
export OPENAI_API_KEY="your-openai-key"
export CLAUDE_API_KEY="your-claude-key"
export GEMINI_API_KEY="your-gemini-key"
```

---

## Usage

1. Run the chatbot:

```bash
python chatbot.py
```

2. Ask queries about products, sales, or categories. Example:

* “Do you have black hats?”
* “What is on sale today?”
* “Show me shoes under \$100.”

3. The chatbot selects an appropriate LLM or user-selected model and responds using the **conversation history** of that model.

---

## Example Queries

* “What discounts are available today?”
* “Do you have any hats in stock?”
* “Show me products under \$50.”
* “Are there any ongoing promotions for accessories?”

---

## How It Works

1. **User Input**: User types a query about the store.
2. **Model Selection**: The chatbot selects or switches between GPT, Claude, LLaMA, or Gemini based on settings or user preference.
3. **LangChain Processing**: Query goes through LangChain pipelines, optionally using a product knowledge base.
4. **Conversation History**: Each model maintains its own history to give context-aware responses.
5. **AI Response**: Selected LLM generates the response.
6. **Output**: Chatbot replies with relevant product information, sale updates, or guidance.

---

## Contributing

Contributions are welcome!

* Add more product categories or LLMs.
* Integrate real-time inventory or sales APIs.
* Improve conversation history handling and multi-model logic.

---

## License

This project is licensed under the MIT License.

---


