# COMP 3610 Assignment 3: LLM-Powered Applications & Distributed Computing

This repository contains my submission for **COMP 3610 Big Data Analytics Assignment 3**. The assignment combines **distributed data processing with PySpark**, a **Retrieval-Augmented Generation (RAG) pipeline** over transportation-policy documents, and an **integrated natural language analytics system** that routes questions to the appropriate backend.

## Project Overview

The system is divided into three main components:

1. **Distributed Data Processing with Spark**
   - Load the January 2024 NYC Yellow Taxi dataset
   - Clean invalid records and engineer new features
   - Perform analytical queries using Spark SQL
   - Demonstrate caching, partitioning, and execution-plan analysis

2. **RAG Pipeline over Transportation Documents**
   - Collect and parse transportation-related PDF documents
   - Split documents into chunks and generate embeddings
   - Store embeddings in ChromaDB
   - Retrieve relevant chunks and generate grounded answers using an LLM

3. **Integrated Analytics Application**
   - Route user queries into **DATA**, **DOCUMENT**, or **HYBRID**
   - Translate natural language DATA questions into Spark SQL
   - Use the RAG pipeline for DOCUMENT questions
   - Combine both sources for HYBRID questions

## Repository Contents

- `assignment3.ipynb` — Main notebook containing all code, outputs, and analysis
- `docs/` — Curated PDF document corpus used for the RAG system
- `requirements.txt` — Python dependencies
- `README.md` — Project description and setup instructions
- `.gitignore` — Excludes data files, ChromaDB folders, caches, and temporary files

## Setup Instructions

**Recommended Python version: Python 3.12**

### 1. Clone the repository
```bash
git clone <https://github.com/182bry/COMP3610_A3.git>
cd COMP3610_A3
```

### 2. Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows:
```bash
venv\Scripts\activate
```

On macOS/Linux:
```bash
source venv/bin/activate
```

### 3. Upgrade pip if needed:
```bash
python -m pip install --upgrade pip
```

### 4. Install dependencies:
```bash
pip install -r requirements.txt
```

## How to Run: 
Open the notebook:
```bash
jupyter notebook assignment3.ipynb
```

Then run the notebook from top to bottom.

The notebook includes code to:

- download the NYC taxi dataset programmatically
- load and process the data in Spark
- build ChromaDB collections from the PDF corpus
- run the RAG pipeline
- evaluate retrieval and answer quality
- demonstrate the integrated routing system

Important Notes
- The NYC taxi parquet file is not committed to the repository.
- ChromaDB collections are not committed and are generated locally.
- The notebook should be run with outputs visible for grading.
- The docs/ directory is included because it forms part of the required document corpus.


**AI Assistance Disclosure:**
AI tools were used during the development of this assignment for learning support, debugging assistance and explanation of concepts. All final code, analysis, and interpretations were reviewed, understood, and adapted by me before submission.

**Tools and Technologies Used:**
- PySpark for distributed data processing
- Pandas / NumPy for evaluation and tabular summaries
- PyPDF + LangChain for document loading and chunking
- Sentence-Transformers for embeddings
- ChromaDB for vector storage and retrieval
- OpenAI-compatible API client for LLM interaction
- Matplotlib / Seaborn for visualizations

Author:
Bryanna Jodha
