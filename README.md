# Corporate-analysis-and-AI-summarization 

An AI-powered company summarization and evaluation project that uses Large Language Models (LLMs) to turn corporate records into concise, structured insights for business screening and due diligence.

The project compares three LLMs using the same 50 company records, evaluates their summarization quality, and presents the generated summaries through a FastAPI web application.

## Project Overview

Reviewing company information can be time-consuming, especially when records contain several years of financial statements, shareholder information, and litigation history.

This project explores how LLMs can summarize these records while preserving important information and highlighting potential financial and legal concerns.

The main objectives are to:

- Analyze company profiles, ownership structures, financial performance, and litigation records.
- Generate summaries using three different LLMs.
- Compare summarization quality, factual consistency, completeness, and response times.
- Evaluate the models using source-based reviews and automated factual checks.
- Select a model for integration with the existing FastAPI summary viewer.

## Dataset

The dataset contains 50 synthetic Malaysian companies across 11 industries.

| Dataset Characteristic | Result |
|---|---:|
| Total companies | 50 |
| Industries | 11 |
| Active companies | 48 |
| Companies winding up | 2 |
| Companies with litigation records | 18 |
| Companies with negative net profit | 11 |
| Companies with negative operating cash flow | 11 |
| Companies with declining revenue | 12 |
| Companies without financial-year records | 3 |

Each company record contains five main components: registration number, company profile, relationships, financial information, and litigation.

## Models Evaluated

Three LLMs were tested using the same company records and summarization instructions to support a consistent comparison.

| Model | API Provider | Summaries Generated |
|---|---|---:|
| Gemini 3.1 Flash-Lite | Google Gemini API | 50 |
| GPT-OSS 120B | Groq API | 50 |
| Qwen 3.8 27B | Groq API | 50 |
| **Total** | | **150** |

All generated summaries are stored as JSONL files in the `summaries/` directory.

## Methodology

The project follows five main stages.

### 1. Data Exploration

Python and Pandas were used to examine company characteristics, industry distribution, financial history, missing information, and potential risk indicators.

### 2. LLM Summarization

Each model received the same company record and prompt.

The prompt focused on business activities, ownership, financial performance, cash flow, litigation, and areas requiring further investigation.

Responses were saved after each successful API request to avoid losing completed work when rate limits interrupted execution.

### 3. Summary Evaluation

Summarization quality was assessed using four criteria:

| Criterion | Weight |
|---|---:|
| Factual Accuracy | 35% |
| Information Coverage | 30% |
| Decision Usefulness | 20% |
| Clarity and Conciseness | 15% |

The evaluation includes recorded reviews of five company records across three models, giving 15 review entries.

Additional rule-based checks were applied to all 150 summaries to identify omissions or contradictions involving company winding-up status, missing financial records, and litigation.

### 4. Model Comparison

The automated factual checks produced the following results:

| Model | Checks Passed | Flagged |
|---|---:|---:|
| Gemini 3.1 Flash-Lite | 48/50 | 2 |
| GPT-OSS 120B | 49/50 | 1 |
| Qwen 3.8 27B | 50/50 | 0 |

These checks only assess selected critical facts. A passing result does not establish complete factual accuracy.

The recorded review scores were tied at 4.0/5 across all three models. Gemini 3.1 Flash-Lite was exported by the notebook's selection process, but the evaluation does not establish that it is objectively superior.

A source-based inspection also identified an incorrect litigation claim total in a Gemini summary, demonstrating the importance of independently verifying LLM-generated financial and legal statements.

### 5. FastAPI Integration

The selected model's summaries were exported to `summaries/best_model.jsonl`.

The supplied FastAPI application displays company records and allows summary versions to be compared side by side.

The application reads previously generated summaries rather than calling the LLM APIs during viewing.

## Project Structure

```text
corporate-intelligence-engine/
│
├── app/                         # FastAPI application
├── data/
│   └── companies.jsonl          # Original company dataset
│
├── summaries/
│   ├── v1.jsonl                 # Gemini summaries
│   ├── groq_gptoss120b.jsonl    # GPT-OSS summaries
│   ├── qwen.jsonl               # Qwen summaries
│   └── best_model.jsonl         # Selected model output
│
├── OneCredit_Assessment.ipynb   # Data analysis and LLM benchmarking
├── factual_checks.csv           # Automated factual checks
├── human_reviews.json           # Recorded evaluation scores
├── winner_details.json          # Model selection information
├── api_timings.jsonl             # API performance records
├── CASE_STUDY.md                 # Detailed methodology and findings
├── README.md
├── pyproject.toml
└── uv.lock
```

## Installation and Usage

### Requirements

- Python 3.14
- uv package manager
- API keys for Google Gemini and Groq, if regenerating summaries

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/corporate-intelligence-engine.git
cd corporate-intelligence-engine
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure API keys

Create a `.env` file in the project directory:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
```

API keys are only needed when generating new summaries. Existing summaries can be viewed without them.

The `.env` file must not be committed to GitHub.

### 4. Run the Jupyter notebook

Install Jupyter if it is not already included in the project dependencies:

```bash
uv add jupyter ipykernel
```

Start Jupyter:

```bash
uv run jupyter lab
```

Open `OneCredit_Assessment.ipynb` to review the analysis, model comparison, summarization process, and evaluation results.

Running the API generation cells may use free-tier quotas. The notebook reuses previously saved summaries when available.

### 5. Run the FastAPI application

```bash
uv run uvicorn app.main:app --reload --port 8000
```

Open:

http://localhost:8000

The application allows users to inspect company records and compare the saved summary versions.

## Key Findings

All three models successfully generated summaries for the 50 companies.

The results showed differences in summary presentation, response time, and coverage of important information. Some generated summaries also contained numerical or legal inaccuracies despite appearing clear and well structured.

The experiment reinforced the importance of evaluating LLM summaries against their original source records rather than relying on readability alone.

The current evaluation is exploratory. A larger independent review sample and claim-level factual validation would be required before relying on the system for operational decisions.

## Future Improvements

Future development could include:

- Python-based verification of financial calculations and litigation claim amounts.
- Additional source-based evaluations across more company records.
- More detailed checks for unsupported numerical and legal statements.
- Improved prompt consistency and structured summary templates.
- Expanded benchmarking using additional models and repeated experiments.

## Case Study

The full methodology, evaluation results, limitations, and improvement recommendations are documented in [CASE_STUDY.md](CASE_STUDY.md).

## Tools and Technologies

Python, Pandas, Jupyter Notebook, FastAPI, Pydantic, Google Gemini API, Groq API, Large Language Models, and JSONL.

## AI Assistance Disclosure

AI tools were used to assist with code development, debugging, evaluation design, and documentation. Company summaries were generated using the three models listed above. Model outputs were assessed using the recorded review scores and automated checks, with their limitations documented in the case study.
