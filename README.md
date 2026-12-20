# Knowledgebase-Vector-ETL

My first research project in AI: a small ETL pipeline that turns a public help-centre knowledge base into vector embeddings, ready for retrieval-augmented generation (RAG). It came out of my early research into how AI assistants could answer questions from a company's own documentation.

This repository was moved here from my earlier GitHub account, which I can no longer sign in to. The original first commit is kept, with the placeholder key in `example.env` shortened.

## What it does

Given a Google Sheet that lists knowledge-base articles (one row per article, with its name and link), the pipeline:

1. **Extracts** each article. It opens the link in headless Chrome with Selenium and pulls the article body with BeautifulSoup.
2. **Transforms** the text. It splits each article into chunks of about 800 words and embeds each chunk with OpenAI's `text-embedding-ada-002`. Each chunk keeps metadata about where it sits in the knowledge base (root, parent sections and article name and link).
3. **Logs progress** back to the sheet. For every row it writes whether the article was extracted, how many chunks it produced, and when.
4. **Saves** the embeddings in batches of 200 as JSON files in a `Chunks/` folder.
5. **Loads** every batch into a Pinecone index under one namespace, through Pinecone's upsert API (`LOAD.py`).

## Flow

```
Google Sheet (article list)
        │
        ▼
Selenium + BeautifulSoup ──► article text
        │
        ▼
800-word chunks ──► OpenAI embeddings ──► Chunks/embeddings_batch_N.json
        │                                         │
        ▼                                         ▼
Sheet log (status, chunks, time)          Pinecone upsert (LOAD.py)
```

## Files

| File | What it does |
| --- | --- |
| `ET with Log.py` | Extract and transform: reads the sheet, scrapes, chunks, embeds, saves JSON batches and logs to the sheet |
| `LOAD.py` | Load: reads every JSON batch in `Chunks/` and upserts the vectors into Pinecone |
| `example.env` | Template for the environment variables (placeholders only) |
| `requirement.txt` | Python dependencies |

## Tech stack

Python, Selenium (headless Chrome), BeautifulSoup, gspread with a Google service account, OpenAI embeddings, Pinecone, python-dotenv.

## Setup

1. Install the dependencies:

   ```
   pip install -r requirement.txt
   ```

2. Copy the environment template and fill in your own values:

   ```
   cp example.env .env
   ```

   | Variable | Meaning |
   | --- | --- |
   | `OPENAI_API_KEY` | Your OpenAI API key |
   | `PINECONE_API_KEY` | Your Pinecone API key |
   | `PINECONE_INDEX_HOST` | The host URL of your Pinecone index |
   | `PINECONE_INDEX_NAME` | Your Pinecone index name |
   | `PINECONE_NAMESPACE` | The namespace to write into |
   | `PINECONE_REGION` | Your Pinecone region |

3. Create a Google Cloud service account with access to Google Sheets and Drive, download its key as `googlekey.json` into this folder, and share your sheet with the service account's email. Both `.env` and `googlekey.json` are ignored by git, so they are never committed.

4. Have Chrome installed for Selenium.

## Usage

1. Make a Google Sheet with columns named `Leaf name` and `Leaf Link`, one article per row.
2. Run the extract and transform step and type the sheet tab's name when asked:

   ```
   python "ET with Log.py"
   ```

3. Load the vectors into Pinecone:

   ```
   python LOAD.py
   ```

## Notes

- This is early research code, kept as it was. It uses the older `openai==0.28` SDK and `pinecone-client==3.1.0`.
- The sheet name and the Pinecone namespace are set in the scripts; change them to match your own setup.

## About me

I'm Krishna Kumar (Kk), an AI engineer. More of my work is at [kk-viber.github.io](https://kk-viber.github.io).
