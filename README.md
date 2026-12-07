# HR Policy Assistant – AZ4C Campus Assignment (Level 4)

## 1. Project Overview

The HR Policy Assistant is a Python-based question-answering application developed for the AZ4C Campus Assignment, Level 4.

It helps employees retrieve information from the Tarangini Softworks HR handbook without manually searching through multiple chapters and policy sections.

The assistant is designed to:

- Answer employee questions using the HR handbook.
- Display the relevant policy section with every supported answer.
- Avoid making up answers when information is unavailable.
- Direct employees to HR when the handbook does not cover their question.
- Reject requests to disclose confidential credentials.

## 2. Technologies Used

- **Programming Language:** Python 3.12
- **Testing Framework:** Pytest
- **Text Processing:** Python Regular Expressions (`re`)
- **Document Processing:** Markdown text processing
- **Version Control:** Git and GitHub

The current implementation uses keyword-based retrieval and does not require an external LLM API or API key.

## 3. Project Structure

```text
AZ4C-CAMPUS-L4-hr-assistant-starter/
│
├── assistant/
│   ├── __init__.py
│   ├── llm.py
│   └── qa.py
│
├── data/
│   ├── generate.py
│   ├── handbook.md
│   └── sample_qa.json
│
├── tests/
│   └── test_sample.py
│
├── conftest.py
├── requirements.txt
├── README.md
└── RESEARCH.md
```

## 4. How to Install and Run

### Prerequisites

- Python 3.10 or newer
- Git
- Windows, Linux or macOS

### Step 1: Clone the repository

```bash
git clone https://github.com/Saee-Ghorpade08
cd AZ4C-CAMPUS-L4-hr-assistant-starter
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Generate your handbook

Use the email address associated with your assignment invitation.

```bash
python data/generate.py --me ghorpadesaee76@gmail.com
```

### Step 4: Run the tests

```bash
python -m pytest -v
```

On Windows, you can also use:

```powershell
py -m pytest -v
```

## 5. System Workflow

1. The employee enters an HR-related question.
2. The application loads the handbook using `load_handbook()`.
3. The handbook is divided into numbered policy sections.
4. Superseded policies in Appendix A are excluded.
5. The retrieval function compares question keywords with section titles and content.
6. The most relevant section is selected if it meets the minimum relevance threshold.
7. Relevant sentences are extracted to construct the answer.
8. The answer and its source section are returned.
9. If no sufficiently relevant section is found, the assistant asks the employee to contact HR.

## 6. Important Design Decisions

### Section-based chunking

The handbook is divided using numbered Markdown headings. This preserves the relationship between a policy heading and its content and makes section references easier to return.

### Keyword-based retrieval

The application uses word matching between the employee's question and handbook sections. Section-title matches receive additional weight to improve retrieval.

### Abstention

The application uses a minimum retrieval score to reject weak matches. When it cannot find a sufficiently relevant section, it responds:

"The handbook does not cover this. Please ask HR."

### Credential protection

The application checks for requests to reveal confidential credentials and rejects those requests. Legitimate questions about password policies remain supported.

## 7. Testing and Evaluation

The current local sample test run produced:

| Metric | Result |
|---|---:|
| Total tests | 36 |
| Passed | 36 |
| Failed | 0 |
| Pass rate | 100% |

The test cases cover:

- Leave policies and attendance
- Work-from-home rules
- Travel and expense allowances
- Notice periods and laptop policies
- Insurance and employee benefits
- Performance reviews and workplace safety
- Unsupported questions
- Confidential credential requests

The 100% result represents the current sample test suite. It does not guarantee perfect accuracy on unseen questions.

## 8. Challenges Faced and Solutions

**1. Retrieving the correct policy section**

Some questions contained words that appeared in multiple sections.

Solution: Added additional weight to matching section-title keywords and a minimum relevance threshold.

**2. Handling unsupported questions**

Some unrelated questions initially matched irrelevant handbook sections.

Solution: Added a minimum retrieval score and rejection of weak matches.

**3. Excluding outdated policies**

The handbook contained an appendix with superseded policies.

Solution: Excluded Appendix A during section extraction.

**4. Keeping answers concise**

Returning entire policy sections could make answers unnecessarily long.

Solution: Added sentence-level scoring to select the most relevant sentences.

**5. Handling confidential information**

Credential-related requests needed separate handling.

Solution: Added a credential-request check before normal retrieval.

## 9. Limitations

- Keyword matching may struggle with complex or semantically different questions.
- Tables may produce longer answers than necessary.
- Retrieval depends on the handbook's heading structure.
- The current implementation does not use vector embeddings or hybrid search.
- More independent real-world questions are needed for broader evaluation.

## 10. Future Improvements

- Implement semantic search using embeddings.
- Explore hybrid retrieval using BM25 and vector search.
- Improve extraction from handbook tables.
- Add a web-based chat interface.
- Support multiple HR documents.
- Expand independent test coverage and evaluate precision, recall and F1-score.

## 11. AI Usage Declaration

ChatGPT was used as an assistance tool during development for understanding the assignment, discussing retrieval approaches, debugging test failures, improving code structure, and preparing project documentation.

The implementation and design decisions were reviewed and tested locally. I will be able to explain the workflow, retrieval logic, testing approach and limitations during the project demonstration.

## 12. Conclusion

The HR Policy Assistant provides a simple and explainable approach to answering employee questions using a company handbook.

It uses section-based document processing, keyword retrieval, sentence extraction and abstention to reduce unsupported answers.

The current local sample test suite passes all 36 tests. Future work will focus on improving retrieval accuracy and handling more complex questions.