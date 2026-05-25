## Cursor Cloud specific instructions

### Repository structure

This is a small Python educational repository with two artifacts:

- **Streamlit Apriori app** — the main product, source lives inside `apriori-association-app.zip` (pre-extracted to `apriori-app-contents/`). It mines Frequent Itemsets and Association Rules from CSV transaction data.
- **NLP Exercise notebook** — standalone Jupyter/Colab notebook (`NLP Exercise .ipynb`) demonstrating TF-IDF with gensim/nltk.

### Running the Streamlit app

```bash
cd apriori-app-contents
streamlit run app.py --server.port 8501 --server.headless true
```

A sample CSV is at `apriori-app-contents/transactions_sample.csv`.

### Dependencies

All Python packages are installed globally via pip. The combined set is:
`streamlit pandas mlxtend matplotlib networkx gensim nltk`

Requirements for the Streamlit app specifically are in `apriori-app-contents/requirements.txt`.

### Gotchas

- The app README says `streamlit run app.py` — the correct command is `streamlit run app.py` (Streamlit CLI uses `run`).
- There are no automated tests, linter configs, or build steps in this repository.
- The zip archive and extracted folder coexist; the extracted `apriori-app-contents/` directory is the working copy.
