# LLM Gateway Project

## 🏗️ Live Project View

For a visual overview of the repository structure, dependencies, and architectural workflow, please view the **Live Page**:

👉 **[Click Here to Open Live Page](index.html)**

## 📌 About

This repository contains a Jupyter Notebook (`llm_gateway_work.ipynb`) that demonstrates how to build an LLM Gateway using **LiteLLM** and **LangChain**.

### Features
- **Unified API:** Call OpenAI, Anthropic, and Groq with one function.
- **Fallbacks:** Automatic retry logic if a provider goes down.
- **Routing:** Smart load balancing based on latency, cost, or availability.
- **Caching:** Reduce costs by caching repeated queries.
- **Guardrails:** PII redaction and prompt injection detection.

## 🛠️ Requirements

- Python >= 3.10.2
- API Keys for desired providers (OpenAI, Anthropic, Groq, etc.)

## 📂 Repository Structure

```
.
├── .ipynb_checkpoints/
├── index.html              # Live overview page
├── llm_gateway_work.ipynb  # Main implementation notebook
├── pyproject.toml          # Project metadata
└── README.md
```

## 🚀 Getting Started

1. Clone the repository.
2. Set up your environment (Python 3.12 recommended).
3. Create a `.env` file with your API keys:
   ```env
   OPENAI_API_KEY=sk-...
   ANTHROPIC_API_KEY=sk-ant-...
   GROQ_API_KEY=gsk_...
   ```
4. Open `index.html` in your browser to view the project live page.
5. Run `llm_gateway_work.ipynb` to explore the implementation.