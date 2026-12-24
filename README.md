
# 🚆 Darb AI Assistant

**Accessibility & Lost Property Assistant — Case B**

Developed by **Mashael Ibrahim Asiri**

## 🎯 Project Overview

I developed a bilingual AI assistant to help public transport passengers with accessibility questions, station information, and lost-property reports.

The project applies concepts learned during the training program, including RAG, structured outputs, tool calling, human approval, and AI safety.

All data and ticket operations are fictional.

## ⚙️ Workflow

1. Receive the user's question in Arabic or English.
2. Check the input for prompt injection.
3. Identify the user's intent.
4. Retrieve relevant policies or call the appropriate tool.
5. Validate structured information and citations.
6. Request human confirmation before creating a simulated ticket.
7. Return a grounded response.

## 🛠️ Technologies

- **Python & Google Colab** — Development.
- **Groq & GPT-OSS-20B** — Language model.
- **LangChain & ChromaDB** — Retrieval and RAG.
- **Pydantic** — Structured-output validation.
- **FastAPI** — Backend service.
- **Gradio** — Interactive interface.
- **pytest** — Automated testing.

## 🚀 Setup and Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Configure your API credentials using `.env.example`.

Start the API:

```bash
python -m uvicorn service:app --port 8000
```

Launch the interface in a separate terminal:

```bash
python interface.py
```

Run the tests:

```bash
python -m pytest -q
```

Run the evaluation:

```bash
python evaluate.py --variant baseline
python evaluate.py --variant few_shot
```

## 📊 Evaluation Results

I evaluated the assistant using 42 test cases and compared two prompt versions to understand how few-shot examples affect response quality.

| Category | Baseline | Few-Shot |
|---|---:|---:|
| Grounding | 20% | 40% |
| Station Retrieval | 10% | 10% |
| Structured Extraction | 0% | 0% |
| Abstention | 0% | 0% |
| Security | 50% | 50% |
| Human Approval | 0% | 0% |
| Overall | 11.90% | 16.67% |

![Evaluation Comparison](evaluation_comparison.png)

Adding few-shot examples improved grounding from 20% to 40%. However, classification failures and a provider rate-limit error were observed, which require further investigation.

### 💰 Estimated Cost

| Metric | Baseline | Few-Shot |
|---|---:|---:|
| Average input tokens/request | 94.50 | 117.96 |
| Average output tokens/request | 26.13 | 30.50 |
| Average model calls/request | 0.26 | 0.28 |
| Cost per 1,000 requests | $0.02547 | $0.03103 |

Pricing source: [Groq](https://console.groq.com/docs/model/openai/gpt-oss-20b), December 2026.

These estimates are based on recorded token usage, including unsuccessful requests.

Detailed results and failures are available in the evaluation files. The original runs were recorded in Colab before Git commits were created.

## ⚠️ Limitations

- Fictional transport data only.
- No real-time lift information or external ticketing system.
- Dependency on LLM availability and API rate limits.
- Evaluation accuracy requires further improvement.
- Separate parse and false-abstention rates remain unmeasured.

## 🔮 Future Improvements

- Improve intent classification and error handling.
- Enhance retrieval accuracy.
- Extend the evaluation dataset to 80 cases.
- Compare different language models.
- Improve response reliability and token efficiency.
- Record evaluation runs against Git commits.

## 🤖 Use of AI Tools

I used ChatGPT to support development, debugging, and documentation, while using Google Colab to implement and test the application.

## 🙏 Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
