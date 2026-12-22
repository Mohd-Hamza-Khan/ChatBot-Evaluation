# 🤖 ChatBot Evaluation Framework

<p align="center">
  <b>A lightweight, robust pipeline for evaluating LLM chatbots using LangSmith and LLM-as-a-Judge metrics.</b>
</p>

---

## 🚀 Overview

Evaluating conversational AI models is crucial for ensuring accuracy, conciseness, and reliability. This project provides a streamlined evaluation pipeline built with **LangSmith** and **OpenAI/OpenRouter APIs**. It automates dataset management, tests chatbot responses against predefined test cases, and applies automated evaluation metrics (including LLM-as-a-Judge correctness and length-based concision).

---

## ✨ Key Features

- **Dataset Management**: Programmatically creates and populates evaluation datasets in LangSmith.
- **LLM-as-a-Judge Evaluation**: Uses an expert prompt setup to grade factual correctness against reference answers.
- **Custom Metrics**: Includes programmatic length-based concision checks.
- **LangSmith Tracing & Analytics**: Seamlessly logs experiment runs to track performance and test outcomes.

---

## 🛠️ Tech Stack

- **Python** (3.12+)
- **LangSmith** (Dataset creation, experiment runner, tracing)
- **OpenAI / OpenRouter API** (Chat completions & LLM evaluation)
- **Jupyter Notebook** (`chatbot_evaluation.ipynb`)

---

## 📦 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/Mohd-Hamza-Khan/ChatBot-Evaluation.git
cd ChatBot-Evaluation
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your API credentials:
```env
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true

JARVIS_BASE_URL=your_api_base_url
JARVIS_API_KEY=your_api_key
OPENROUTER_MODEL=your_model_name
```

### 4. Run the Evaluation
Open `chatbot_evaluation.ipynb` in your Jupyter environment or IDE, and run the cells to initialize the dataset, execute the chatbot app, and run evaluations on LangSmith!

---

## 📊 Evaluation Metrics

1. **Correctness (LLM-as-a-Judge)**: An LLM evaluates the predicted answer against the reference answer and grades it as `CORRECT` or `INCORRECT`.
2. **Concision**: Checks whether the generated response stays concise (less than 2x the length of the reference answer).

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
