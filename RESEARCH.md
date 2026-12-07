# Research: HR Policy Assistant

## 1. Project Overview

The HR Policy Assistant is a question-answering system that helps employees find information from a company HR handbook.

The system retrieves relevant policy sections and generates answers based only on the handbook. If the handbook does not contain the requested information, it responds by asking the employee to contact HR.

## 2. Document Chunking Approaches

I considered the following approaches:

| Approach | Description | Advantages | Limitations |
|---|---|---|---|
| Fixed-size chunking | Splits text into chunks of a fixed number of characters or tokens | Simple to implement | May split related policy information |
| Paragraph chunking | Splits the document by paragraphs | Preserves paragraph context | May separate a heading from its content |
| Section-based chunking | Splits the handbook using numbered policy headings | Preserves policy structure and section references | Depends on consistent document headings |

**Selected approach: Section-based chunking**

The application uses numbered handbook headings to divide the document into policy sections. This makes it easier to retrieve relevant policies and return their section numbers.

Superseded policies in Appendix A are excluded.

## 3. Retrieval Approaches

| Approach | Description | Advantages | Limitations |
|---|---|---|---|
| Keyword matching | Matches words in the question with words in handbook sections | Simple and fast | May retrieve an incorrect section for ambiguous questions |
| TF-IDF | Gives importance to words based on their frequency across documents | Better word weighting | May miss semantic similarities |
| Vector search | Uses embeddings to retrieve semantically similar text | Understands meaning beyond exact keywords | Requires an embedding model and additional setup |

**Selected approach: Keyword-based retrieval**

The application uses word matching and additional weight for words found in section titles. It also applies a minimum relevance score to avoid weak matches.

## 4. Abstention Strategy

Abstention means refusing to provide an answer when the handbook does not contain sufficient information.

The application uses the following rules:

- If no relevant section is found, it returns: "The handbook does not cover this. Please ask HR."
- Weak retrieval matches are rejected using a minimum relevance score.
- Requests to reveal confidential credentials are rejected.
- Password-policy questions are treated as legitimate policy questions.

This helps reduce unsupported answers and protects confidential information.

## 5. Testing and Evaluation

The application was tested using 36 sample questions covering different HR policies.

| Evaluation | Result |
|---|---:|
| Total test cases | 36 |
| Passed | 36 |
| Failed | 0 |
| Test pass rate | 100% |

**Calculation:**

Pass rate = (Passed tests / Total tests) × 100

Pass rate = (36 / 36) × 100 = 100%

The tests check:
- Correct policy section retrieval.
- Required facts in answers.
- Correct handling of unsupported questions.
- Response structure containing `answer` and `section`.

These results represent the sample test suite, not a guarantee of accuracy on every real employee question.

## 6. Limitations

- Keyword matching may struggle with complex or ambiguous questions.
- The current approach does not use semantic embeddings.
- Tables may produce longer answers than necessary.
- The system depends on the handbook's heading structure.
- More real-world questions are needed for broader evaluation.

## 7. Future Improvements

- Implement vector-based semantic search.
- Improve table extraction and concise answer generation.
- Add a web-based employee chat interface.
- Support multiple HR documents.
- Add more independently written test questions.
- Improve retrieval evaluation using precision, recall and F1-score.

## 8. Conclusion

The HR Policy Assistant successfully retrieves information from the handbook using section-based chunking and keyword matching. It also supports abstention for unsupported questions and rejects confidential credential requests.

The current implementation passed all 36 sample tests. Future improvements will focus on semantic retrieval, better table handling and broader real-world evaluation.