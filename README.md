# Simple Llama 3.1 RAG

Three small Jupyter notebooks that demonstrate retrieval-augmented generation (RAG) using Llama 3.1 through Ollama. Ask questions about a PDF or a web page, retrieve relevant text, and generate an answer based on that context.

![Python](https://img.shields.io/badge/Python-3-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

## What is included?

| Notebook | Source | Text splitting | Vector store |
| --- | --- | --- | --- |
| [PDF RAG](Llama3.1_RAG_for_PDF.ipynb) | PDF URL | Fixed-size recursive chunks | Chroma |
| [PDF RAG with LLM chunking](Llama3.1_RAG_for_PDF_with_LLM_Chunking.ipynb) | PDF URL | LLM-generated chunks | Chroma |
| [Web page RAG](Llama3.1_RAG_for_web_url.ipynb) | Web URL | Fixed-size recursive chunks | FAISS |

## How it works

1. Load text from a PDF or web page.
2. Split the text into smaller chunks.
3. Embed the chunks using `nomic-embed-text` and index them.
4. Retrieve relevant chunks for a user's question.
5. Send the retrieved context to Llama 3.1 and show the answer and retrieved text in a Gradio interface.

## Getting started

Install [Ollama](https://ollama.com/download), start its service, and download the two models:

```bash
ollama pull llama3.1
ollama pull nomic-embed-text
```

Clone the repository and install the Python dependencies in a virtual environment:

```bash
git clone https://github.com/ahmedmaged0/Simple-Llama-3.1-RAG.git
cd Simple-Llama-3.1-RAG
pip install jupyter ollama langchain langchain-core langchain-community langchain-text-splitters beautifulsoup4 chromadb gradio faiss-cpu pypdf2 requests torch
jupyter notebook
```

Open one of the notebooks. Change the example PDF or web URL in the code if desired, then run the cells in order. For the web notebook, import `ollama` before the model-pull cell if it is not already imported.

The notebooks use earlier LangChain interfaces. They are educational examples and have not been tested against the latest package versions; some imports may require updates or compatible older versions.

## Limitations

- PDF text extraction works best with text-based PDFs; scanned pages may require OCR.
- Retrieved text may not contain the answer, and the model can still make errors.
- The LLM chunking example is an exploratory alternative, not a benchmark showing improved accuracy.
- Only use sources you have permission to process.

## Author and license

Ahmed Maged, Assistant Professor of Industrial Engineering at the American University of Sharjah.

[Academic website](https://ahmed-maged.vercel.app) · [Google Scholar](https://scholar.google.com/citations?user=vIGImHMAAAAJ)

Licensed under the [Apache License 2.0](LICENSE).

If these notebooks are useful in your teaching, learning, or research, consider starring the repository.
