task 5
### Ablation Study Results

| Version | Configuration | Recall@5 (%) | Accuracy (%) | Kept (%) | Rejected (%) |
|---|---|---:|---:|---:|---:|
| B0 | Naive RAG | 39.13 | 46.67 | 100.00 | 0.00 |
| V1 | + Table-to-text | 28.26 | 45.00 | 100.00 | 0.00 |
| V2 | + Section-based Chunking | 26.09 | 43.33 | 100.00 | 0.00 |
| V3 | + Metadata Filtering | 60.87 | 70.00 | 100.00 | 0.00 |
| V4 | + Per-company Retrieval | 60.87 | 71.67 | 100.00 | 0.00 |
| V5 | + Abstention | 54.35 | 65.00 | 54.35 | 100.00 |

### Pipeline Figure

```mermaid
flowchart TD
    A[HTML Financial Reports] --> B[HTML Parsing and Table-to-Text]
    B --> C[Section-based Chunking]
    C --> D[Chunks with Metadata]
    D --> E[BM25 Index]
    Q[User Question] --> F[LLM-based Query Parsing]
    F --> G[Metadata Filtering]
    E --> G
    G --> H[BM25 Ranking and Per-company Retrieval]
    H --> I[Up to 5 Candidate Chunks]
    I --> J{Answerability Check}
    J -->|Sufficient Evidence| K[Fixed LLM Generator]
    J -->|Insufficient Evidence| L[NOT_FOUND]
    K --> M[Final Answer]
```
### Pipeline Description

The proposed RAG system is designed to retrieve relevant evidence from financial reports for accurate question answering. HTML documents are first parsed using BeautifulSoup, and financial tables are converted into structured text to preserve row labels, column headers, numerical values, and units. Section-based chunking is then applied, with each chunk limited to 1,500 characters and assigned metadata containing the company name, fiscal year, document type, and source file. A BM25 index is constructed for lexical retrieval without using embedding models. For each question, DeepSeek extracts the relevant companies, fiscal year, and document type. Metadata filtering restricts the candidate documents, while BM25 ranking and per-company retrieval help collect relevant evidence, particularly for comparison questions. Finally, an LLM-based answerability check evaluates whether the retrieved evidence is sufficient. Up to five chunks are passed to the fixed generator when sufficient evidence is available; otherwise, the system returns an empty list, resulting in NOT_FOUND.


### Results Analysis

**B0: Naive RAG**

The baseline achieved a Recall@5 of 39.13% and an answer accuracy of 46.67%. Without metadata filtering or structured evidence selection, BM25 often retrieved irrelevant passages from similar companies or different reporting periods.

**V1: Table-to-Text Conversion**

After introducing structured table conversion, Recall@5 decreased to 28.26%, while answer accuracy decreased to 45.00%. Although this component preserved relationships between financial indicators, years, and values, it also changed the textual representation and term distribution of the documents. This may have negatively affected BM25 ranking. Structured tables alone were therefore insufficient to improve retrieval performance.

**V2: Section-based Chunking**

Section-based chunking further reduced Recall@5 to 26.09% and accuracy to 43.33%. The number of chunks increased from 274 to 1,399, potentially creating greater competition among similar passages and fragmenting relevant evidence. However, generator input tokens decreased from 121,537 to 66,806, indicating a potential efficiency benefit.

**V3: Metadata Filtering**

Metadata filtering produced the most significant improvement. Recall@5 increased from 26.09% to 60.87%, while answer accuracy increased from 43.33% to 70.00%. The results indicate that identifying the correct company, fiscal year, and document type is particularly important in financial question answering.

**V4: Per-company Retrieval**

Per-company retrieval increased overall answer accuracy to 71.67%, the highest among all tested configurations. Comparison-question accuracy improved from 25.00% to 33.33%, although overall Recall@5 remained unchanged at 60.87%. This suggests that retrieving evidence separately for each company improves evidence distribution but does not necessarily guarantee that all required financial facts are retrieved.

**V5: Abstention**

The abstention mechanism successfully rejected 100% of unanswerable questions. However, the retention rate of answerable questions decreased to 54.35%, resulting in an overall accuracy of 65.00%. The mechanism was overly conservative and rejected some questions that could have been answered using the corpus.

**Overall Findings**

The experimental results demonstrate that metadata filtering is the most effective component of the proposed retrieval pipeline. V4 achieved the highest answer accuracy, while V5 achieved the strongest rejection performance. These findings highlight the trade-off between retrieval accuracy, answer coverage, and abstention reliability.

### Error Analysis

**Incorrect or Irrelevant Evidence Retrieval**

Financial reports contain similar terminology and financial indicators across different companies and reporting periods. The baseline system struggled to distinguish relevant documents using lexical similarity alone. Metadata filtering substantially reduced this problem, although the final retrieval recall indicates that some relevant evidence was still missing.

**Incomplete Evidence for Comparison Questions**

Comparison questions remained particularly challenging. Although V4 retrieved passages separately for each company, its comparison accuracy was only 33.33%. Retrieving passages from both companies does not guarantee that the passages contain the same financial indicator for the requested period. More targeted financial metric matching could improve comparison performance.

**Financial Table Retrieval Errors**

V4 achieved a table-question accuracy of 63.64%, compared with 91.67% for factual questions. Although table conversion preserved financial values and their corresponding labels, lexical retrieval could still fail to match alternative financial terminology or retrieve the most relevant table section. Improved tokenisation, synonym expansion, and financial indicator matching may help address this limitation.

**Overly Conservative Abstention**

V5 rejected all unanswerable questions but also rejected 45.65% of answerable questions. This was the primary limitation of the final configuration. The answerability check could not reliably distinguish between questions that were genuinely unanswerable and questions for which the retrieved evidence was incomplete.

**Future Improvements**

Future work could improve financial-domain tokenisation, introduce query expansion for financial synonyms, refine fiscal-year ranking, and adopt a less conservative abstention strategy. When the initial evidence is insufficient, an additional retrieval attempt could be performed before rejecting the question.



### Task 6: Reflection

If everyone has access to powerful AI agents in ten years, I hope to become someone who can use AI effectively while still thinking independently.

My current goals are to find a suitable job and live a comfortable life. I think these goals will still matter in the future. Besides career achievements, I hope to be known as a reliable, kind, and responsible person.

Even if AI can complete most tasks for me, I would still like to learn new things, travel, and experience different lifestyles. Some experiences are valuable because of the process itself, rather than the final result.

During this course, I used AI to help with programming and assignments. It saved me a lot of time, but sometimes I relied on it too much. When errors occurred, I realised that I did not always fully understand the code. This made me recognise the importance of independent learning and problem-solving.

I believe curiosity, communication skills, independent thinking, and the ability to make decisions will remain valuable. My value should not depend only on my grades, salary, or working efficiency. My interests, relationships, and personal experiences are also important parts of who I am.

Starting tomorrow, I hope to become less dependent on AI-generated answers and spend more time understanding the problems myself. I also want to use the time saved by AI to enjoy life and explore things that genuinely interest me.
