# AI Expense Manager 🧾

Hey! This is a quick project I built using Microsoft's `autogen` library. I always found it annoying to manually categorize all my expenses from long grocery or utility bills, so I made this multi-agent system to do it automatically.

### What it does

You just paste your raw, messy bill text into the script, and a group of AI agents talk to each other to sort it out:
1. **Bill Processing Agent**: This agent acts as the parser. It takes the raw text, extracts the item names and prices, and groups them into clean categories like Groceries, Dining, Utilities, Shopping, or Entertainment.
2. **Expense Summary Agent**: This agent acts as the analyst. It takes the categorized list, calculates the total spending per category, and generates a quick insight report (e.g., telling you what your highest spending category was).

The whole thing runs using `autogen`'s `GroupChat`, meaning the agents literally collaborate to double-check the math and logic before giving you the final output!

### Tech Stack
- **Python** (Jupyter Notebook)
- **Autogen**: To manage the AI agents and orchestrate the group chat.
- **Groq LLM**: Fast inference using Meta's Llama 3.1 8B model.

### How to use

First, install the dependencies:
```bash
pip install autogen groq python-dotenv
```

You'll need a Groq API key to run the model. Just plug your key into the `config_list` in the notebook (where it says `YOUR_GROQ_API_KEY`), paste your bill text into the `bill_text` variable, and run all cells. 

The system will print out a categorized summary and insights at the end. Enjoy!
