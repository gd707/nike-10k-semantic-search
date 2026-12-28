# Nike 10-K Semantic Search

Search a 107-page annual report by meaning. This project retrieves the most relevant text chunks for a question.

## Steps
1. Extract text from the PDF (`pypdf`)
2. Split it into 928 chunks (500 characters, 50 overlap)
3. Create embeddings (`all-MiniLM-L6-v2`)
4. Store them in an in-memory vector store
5. Run similarity search (top 2 matches)

## Results

### Chunking
![Chunking](images/chunking.png)

### Revenue query
![Revenue query](images/revenue_query.png)

### Risk factors query
![Risk query](images/risk_query.png)

## How to run
1. Download the [Nike FY2023 10-K](https://investors.nike.com/sec-filings/all-sec-filings/content/0000320187-23-000039/0000320187-23-000039.pdf) and save it as `nike_10k_2023.pdf`
2. `pip install -r requirements.txt`
3. Run `nike.ipynb`

📧 [devenderpr73@gmail.com](mailto:devenderpr73@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/devenderkumar7)
