# Document Retrieval System using RAG

A Django web application that lets users upload text documents, search them by meaning, and generate answers with a Retrieval-Augmented Generation (RAG) model.

## What it does

- **User accounts:** register and log in (details stored in MySQL).
- **Document upload:** uploaded files are saved locally and also copied to an Amazon S3 bucket.
- **Semantic retrieval:** each document is encoded with the question encoder of Facebook's RAG model (`facebook/rag-sequence-nq`). A query is encoded the same way and compared with every document using cosine similarity. Documents scoring above 0.50 are listed by score, with a download link.
- **Answer generation:** a query is passed through `RagSequenceForGeneration`, which retrieves supporting passages and generates a text answer.

## Tech stack

Python, Django, Hugging Face Transformers (RAG), PyTorch, NumPy, FAISS, MySQL (PyMySQL), AWS S3 (boto3), HTML/CSS.

## Project structure

```
Rag/                  Django project settings and URLs
RagApp/views.py       Upload, retrieval, generation and auth logic
RagApp/templates/     HTML pages
RagApp/static/        CSS and images
database.sql          MySQL schema
RAG_experiments.ipynb Notebook used to test the RAG model
```

## Setup

1. Install Python 3.7+ and MySQL.
2. Create the database:
   ```
   mysql -u root -p < database.sql
   ```
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Set environment variables:
   ```
   MYSQL_USER=root
   MYSQL_PASSWORD=your_mysql_password
   DJANGO_SECRET_KEY=any_long_random_string
   AWS_ACCESS_KEY_ID=your_key          # only needed for S3 upload
   AWS_SECRET_ACCESS_KEY=your_secret
   AWS_S3_BUCKET=your_bucket_name
   ```
5. Run the server:
   ```
   python manage.py runserver
   ```
6. Open http://127.0.0.1:8000/index.html

The RAG model weights download from Hugging Face on first run.
