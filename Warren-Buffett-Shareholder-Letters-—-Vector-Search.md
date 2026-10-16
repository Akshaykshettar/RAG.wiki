Welcome to the RAG wiki!

Overview
This Streamlit application lets users browse shareholder-letter PDFs and search their contents semantically. It uses LanceDB to store text chunks and vectors, and the Sentence Transformers model all-MiniLM-L6-v2 to create embeddings.

The app includes:

A PDF viewer and download button
Semantic search with suggested questions
Search results showing the letter year, source filename, text excerpt, and distance

Overview
This Streamlit application lets users browse shareholder-letter PDFs and search their contents semantically. It uses LanceDB to store text chunks and vectors, and the Sentence Transformers model all-MiniLM-L6-v2 to create embeddings.

The app includes:

A PDF viewer and download button
Semantic search with suggested questions
Search results showing the letter year, source filename, text excerpt, and distance

Project files
streamlit_app/app.py — Streamlit interface and search experience
streamlit_app/create_embeddings.py — PDF extraction, chunking, embedding, and database creation
share-holder-letters/ — source PDF files
lancedb_data/ — locally generated LanceDB database
requirements.txt — Python dependencies
Dockerfile — container build and startup configuration

Add shareholder letters
Place PDF files in share-holder-letters/ at the project root. Each filename must contain a four-digit year


The ingestion script reads the year from the filename and uses it as document metadata. It extracts text from PDFs; scanned or image-only PDFs may require OCR before they can be searched.

Run locally
Use Python 3.10 or a compatible Python environment, then run these commands from the project root:


Open the local URL printed by Streamlit, usually http://localhost:8501.
