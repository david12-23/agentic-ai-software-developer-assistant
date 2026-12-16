# Agentic AI Software Developer Assistant

An AI-assisted software development workflow built using Python, Retrieval-Augmented Generation (RAG), FAISS, Sentence Transformers, and LangGraph.

The project analyzes GitHub repositories, retrieves relevant source code, detects potential bugs, performs code reviews, generates fix recommendations, and creates test-case drafts through a multi-step agentic workflow.

## Project Overview

The Agentic AI Software Developer Assistant aims to simplify software repository analysis by combining semantic code retrieval with automated analysis and workflow orchestration.

It uses a structured pipeline to inspect source code and generate useful development insights.

## Key Features

- GitHub repository loading and source-code extraction
- Intelligent code chunking
- Text embeddings using Sentence Transformers
- FAISS vector database creation
- Semantic code retrieval using RAG
- Repository structure analysis
- Potential bug detection
- Automated code review
- Fix recommendations
- Test-case draft generation
- LangGraph workflow orchestration
- Project evaluation and report generation

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Google Colab | Development environment |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| RAG | Relevant source-code retrieval |
| LangGraph | Workflow orchestration |
| Pandas | Data processing |
| GitHub API | Repository access |

## Project Architecture

1. GitHub Repository Loader
2. Source Code Extraction
3. Code Chunking
4. Embedding Generation
5. FAISS Vector Database
6. RAG Retrieval
7. Repository Analyzer
8. Bug Detection
9. Code Review
10. Fix Recommendation Generator
11. Test Generation
12. LangGraph Orchestration
13. Evaluation and Reporting

## Project Validation

All 13 project validation checks passed successfully.

```text
PASS - Repository loaded
PASS - Chunks created
PASS - Embeddings generated
PASS - FAISS database created
PASS - RAG retrieval working
PASS - Repository analyzer working
PASS - Bug detection completed
PASS - Code review completed
PASS - Recommendations generated
PASS - Test generation completed
PASS - LangGraph executed
PASS - Evaluation completed
PASS - README created

Total checks: 13
Passed: 13

PROJECT STATUS: SUCCESS
```

## Repository Structure

```text
agentic-ai-software-developer-assistant/
│
├── Agentic_AI_Software_Developer_Assistant.ipynb
├── README.md
├── requirements.txt
├── screenshots/
│   ├── repository_loaded.png
│   ├── rag_retrieval.png
│   ├── bug_detection.png
│   ├── code_review.png
│   ├── langgraph_execution.png
│   └── final_validation.png
│
└── outputs/
    ├── analysis_report.json
    └── code_review.csv
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/agentic-ai-software-developer-assistant.git
```

2. Open the Google Colab notebook.

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Run the notebook cells in sequence.

5. Configure the GitHub repository URL in the configuration section.

6. Execute the workflow and review the generated reports.

## Limitations

- Bug detection and code review use programmed rules and heuristics.
- Test generation produces draft test cases.
- RAG retrieves relevant code context; retrieval alone does not constitute LLM-generated reasoning.
- Results should be reviewed by a developer before applying suggested changes.

## Future Improvements

- Integrate an LLM for contextual code explanations.
- Add an LLM-powered debugging agent.
- Implement cross-encoder reranking.
- Generate executable unit tests.
- Add automated code repair with human approval.
- Build a Streamlit web interface.
- Integrate GitHub Actions for continuous integration.

## Author

**David Raj**

AI/ML Engineer | Python | Generative AI |
