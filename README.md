# enterprise-rag-system
An enterprise document Q&amp;A system using Retrieval-Augmented Generation (RAG), with a focus on dynamic document-level access control.

# Enterprise Document Retrieval-Augmented Generation (RAG) System

**Project Status:** In Progress 🚧

## About the Project

I am currently working on an Enterprise Document Retrieval-Augmented Generation (RAG) System as my final-year academic project.

The goal is to develop a system that allows users to ask questions about enterprise documents and receive relevant answers based on the documents they are authorized to access.

## Problem Statement

Traditional RAG systems can face challenges when handling enterprise documents with different access permissions.

This project explores how dynamic document-level access control can be implemented while maintaining retrieval efficiency and answer relevance.

## Research Focus

- Dynamic document-level access control.
- Permission-aware document retrieval.
- Reducing unnecessary document re-indexing.
- Maintaining Top-K retrieval performance.
- Preventing unauthorized document access.

## Planned Technology Stack

- Python
- Google Colab
- Sentence Transformers
- Vector Database (Qdrant)
- PostgreSQL
- Retrieval-Augmented Generation (RAG)
- Streamlit (planned interface)

*Technologies and implementation details may change as development progresses.*

## Planned System Workflow

1. Upload and process enterprise documents.
2. Split documents into smaller chunks.
3. Generate embeddings.
4. Store embeddings in a vector database.
5. Manage users and document permissions.
6. Retrieve only authorized documents.
7. Generate answers using retrieved information.
8. Provide relevant document citations.

## Current Progress

- [x] Project topic selected.
- [x] Initial problem statement identified.
- [x] Preliminary research direction defined.
- [ ] Literature review.
- [ ] Dataset preparation.
- [ ] Basic RAG implementation.
- [ ] Dynamic access control implementation.
- [ ] Experimental evaluation.
- [ ] Final system development.

## Research Objective

To investigate how dynamic access control can be implemented in enterprise RAG systems while balancing security, indexing overhead, and retrieval performance.

## Author

Final-Year Student | Aspiring AI/ML and Python Developer

This repository will be updated as the research and implementation progress.
