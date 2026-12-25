# Skill Nexis – LLM Development Week 3

## Assignment 3: Document Retrieval Evaluation
## Mini Project 3: Chat with Your Notes

### Project overview
This project demonstrates a small PDF question-answering workflow using document extraction, page-aware chunking, TF-IDF vector embeddings, cosine-similarity retrieval, source-page references, and an abstention response when evidence is insufficient.

### Files
- `Week_3_Document_Retrieval_RAG.ipynb` – runnable notebook.
- `sample_study_notes.pdf` – sample text-based PDF used as the knowledge source.
- `retrieval_evaluation_results.csv` – ten questions evaluated with two chunk sizes.
- `README.md` – project overview and run instructions.

### How to run
1. Extract the ZIP folder.
2. Open `Week_3_Document_Retrieval_RAG.ipynb` in Google Colab or Jupyter.
3. Keep `sample_study_notes.pdf` in the same folder as the notebook.
4. Install dependencies if required: `pymupdf`, `scikit-learn`, and `pandas`.
5. Run all cells from top to bottom.
6. Review the retrieval table and saved CSV results.

### Method
1. Extract text from each PDF page and retain its page number.
2. Split the text into chunks, testing 60-word and 120-word chunk sizes.
3. Convert chunks and questions into TF-IDF vectors.
4. Rank passages using cosine similarity.
5. Display retrieved evidence and source page numbers.
6. Abstain with `I could not find this in the document` when the top similarity is below the threshold.

### Important note
TF-IDF vectors are a lightweight numerical text-vector baseline, not contextual neural embeddings. For stronger semantic retrieval, replace `TfidfVectorizer` with a sentence-transformers embedding model while retaining the same retrieval and evaluation workflow.
