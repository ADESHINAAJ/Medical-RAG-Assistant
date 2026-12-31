# Medical RAG Assistant

A question-answering prototype that retrieves passages from a 4,114-page medical reference and has Mistral-7B answer from them, with citations. It compares three ways of using the same model: a plain prompt, engineered prompts, and retrieval-augmented generation (RAG).

> **Prototype only.** This is a learning project, not a medical device. Do not use its output for clinical decisions.

## The problem

Clinicians need quick answers they can trace to a trusted source. A language model on its own answers fluently, but gives the reader no way to check where the answer came from.

## What I built

- **Baseline:** Mistral-7B-Instruct v0.2 (quantised GGUF, run locally with `llama-cpp`), asked five clinical questions directly.
- **Prompt engineering:** five prompt styles (structured, triage, balanced, stepwise, safety-first), giving 25 answers.
- **RAG pipeline:** PDF loading → chunking → sentence embeddings → Chroma vector store → retrieval → an answer in fixed sections with `[src-n]` citations, and an instruction to reply "I don't know" when the evidence is missing.
- **Tuning runs:** three retrievers × five settings × five questions, giving 75 answers.
- **Evaluation:** the same model rates one RAG answer per question, from 1 to 5, for groundedness and relevance.

The five questions cover sepsis, appendicitis, patchy hair loss, brain injury and leg fracture.

## Retrievers compared

All three use `all-MiniLM-L6-v2` embeddings.

| Retriever | Chunk size / overlap (characters) | Search | What I observed |
|---|---|---|---|
| 1 | 800 / 120 | Similarity | Focused answers; used for the evaluation |
| 2 | 1,200 / 180 | Similarity | Broader overviews |
| 3 | 1,500 / 200 | MMR (more diverse results) | Wider coverage, but some less relevant detail |

An initial index used `gte-large` embeddings (1,024 dimensions) over 8,156 chunks of up to 512 tokens.

## Results

- **The RAG answers scored 5 out of 5 for groundedness and relevance on all five questions** in the saved run. The notebook's summary table lists 4 for the sepsis question; that figure was typed in by hand and differs from the saved output.
- **Structure and traceability improved most.** RAG answers follow a fixed layout, and claims point to numbered sources.
- **Truncation affected every approach.** Several answers stop mid-sentence because of token limits.

## What these results do not show

- **The judge is not independent.** Mistral-7B rated its own answers, on five questions, for one retriever. No clinician reviewed them.
- **There is no measured gain over the baseline.** The plain and engineered prompts were compared by reading, not scored.
- **The number of retrieved passages was not really tuned.** The notebook passes `k` in a way the retriever ignores (confirmed with a small test on langchain-core 1.9.8), so every run fetched six passages. The prompt also caps the evidence at 2,500 characters, so later passages are cut or dropped.
- **At least one answer contains a dangerous error.** With Retriever 3, the sepsis answer gives "24 μg/kg/h by continuous IV infusion for 96 hours" as antibiotic therapy. In the source, that dose belongs to a different drug, activated protein C. The answer still carried a citation. A citation shows where text came from, not that it was used correctly.

## Next steps

1. Pass `k` through `as_retriever(search_kwargs=...)` and repeat the tuning.
2. Score all three approaches on a larger question set, using an independent judge and a clinician's review.
3. Measure retrieval directly, for example whether the right passage appears in the top results.
4. Try hybrid keyword and semantic search, and re-ranking. Neither is implemented here.
5. Use a longer context window to reduce truncation.

## Files

```
Medical-RAG-Assistant/
├── NLP_RAG_Medical_Assistant.ipynb   executed notebook
├── data/README.md                    how to supply the source document
├── requirements.txt
└── .gitignore
```

## Reproduce

The project used *The Merck Manual of Diagnosis and Therapy*, 19th edition. It is copyrighted, so neither the PDF nor the notebook outputs that quoted it are included. Use any medical reference PDF you are licensed to use, set its path in the notebook, and run on a GPU (the original run used Google Colab). Results will differ with another source.

## Author

**Adeyemi Adeshina** · [GitHub](https://github.com/ADESHINAAJ) · [LinkedIn](https://www.linkedin.com/in/adeyemi-adeshina-bms-dba/)
