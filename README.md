# LLM Evaluation with LangSmith

This repository contains a **LangSmith evaluation demo** implemented in a Jupyter Notebook. The notebook shows how to build a RAG-style evaluation workflow using `langchain-groq`, `LangSmith`, and HuggingFace embeddings.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Tools and Technologies](#tools-and-technologies)

## Introduction

The demo uses `LLM_Evaluation.ipynb` to demonstrate:

- chat evaluation with a Groq-backed LLM (`ChatGroq`)
- a LangSmith dataset for RAG model assessment
- evaluator functions that compare model responses to reference answers
- a retrieval pipeline using HuggingFace embeddings and an in-memory vector store
- a notebook-first workflow for experimentation and evaluation

The notebook is designed for interactive experimentation in Jupyter and includes examples for both chatbot evaluation and RAG evaluation.

## Features

- **Groq-powered model integration** using `langchain-groq`
- **LLM evaluation via LangSmith** dataset and experiment APIs
- **RAG retrieval pipeline** with web document loading and embedding-based similarity search
- **embeddings** via `sentence-transformers/all-MiniLM-L6-v2`
- **Notebook-based demo** for easy step-by-step execution and iteration

## Installation

1. Clone the repository:

```bash
git clone https://github.com/srijosh/LLM-Evaluation-with-LangSmith.git
```

2. Navigate to the project folder:

```bash
cd LLM-Evaluation-with-LangSmith
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Set up environment variables by creating a `.env` file from `.env.sample`.

## Usage

Open the notebook and run the cells in order:

```bash
jupyter notebook LLM_Evaluation.ipynb
```

## Tools and Technologies

- **LangChain**: orchestration, retrieval, and evaluation workflow
- **langchain-groq**: Groq model integration for LangChain
- **LangSmith**: evaluation dataset and experiment tooling
- **HuggingFace Embeddings**: free sentence embeddings via `sentence-transformers`
- **Jupyter Notebook**: interactive demo environment
- **python-dotenv**: environment variable loading
