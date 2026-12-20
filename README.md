# Knowledgebase-Vector-ETL

My first research project: an ETL pipeline that turns a public help-centre knowledge base into vectors for retrieval (RAG).

## What it does

1. **Extract:** reads a list of article links from a Google Sheet and scrapes each article with headless Chrome (Selenium + BeautifulSoup).
2. **Transform:** splits each article into chunks of about 800 words and embeds them with OpenAI embeddings, keeping the article hierarchy as metadata. Progress is logged back to the sheet.
3. **Load:** upserts the embeddings into a Pinecone index (`LOAD.py`).

## Run it

```
pip install -r requirement.txt
cp example.env .env   # add your own keys
python "ET with Log.py"
python LOAD.py
```

You also need a Google service account key saved as `googlekey.json` (ignored by git).

This repository was moved here from my earlier GitHub account. Its first commit is kept as it was, with the placeholder key in `example.env` shortened.
