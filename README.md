# enterprise-mom-rag-assistant
AI-powered Meeting Minutes Knowledge Assistant using Oracle APEX, Llama 3.2, RAG and Oracle AI Vector Search.
Enterprise MoM Knowledge Assistant

Project Overview

An AI-powered Meeting Minutes of Meeting (MoM) Knowledge Assistant that enables users to retrieve meeting discussions, pending action items, and task completion details using natural-language questions.

The application uses Retrieval-Augmented Generation (RAG), semantic search, and Large Language Models (LLMs) to provide context-aware responses from stored meeting information.

Technology Stack

- Oracle APEX
- Oracle AI Database 26ai
- Llama 3.2
- Nomic Embedding Model
- Oracle AI Vector Search
- Retrieval-Augmented Generation (RAG)
- SQL and PL/SQL

Solution Architecture

Meeting Information
↓
Embedding Generation
↓
Oracle AI Vector Search
↓
Relevant Context Retrieval
↓
Llama 3.2
↓
Context-Aware Response
↓
Oracle APEX Chat Interface

Key Features

- Natural-language querying of meeting information.
- Semantic retrieval of relevant meeting discussions.
- Identification of pending action items.
- Retrieval of task completion status and dates.
- Context-aware responses using RAG.

My Contributions

- Developed an Oracle APEX application for storing and managing meeting information.
- Implemented embedding generation using the Nomic embedding model.
- Integrated Oracle AI Vector Search for semantic retrieval.
- Implemented a RAG workflow using Llama 3.2.
- Enabled conversational access to meeting information through an AI assistant.

Sample Questions

- What was discussed in today's meeting?
- Which action items are still pending?
- What is the completion status of a particular task?
- When was a specific task completed?

Project Objective

To simplify access to meeting knowledge by transforming stored meeting information into a searchable, conversational knowledge assistant.


## Architecture Diagram

```mermaid
flowchart TD
    A[Meeting Information] --> B[Embedding Generation]
    B --> C[Oracle AI Vector Search]
    C --> D[Relevant Context Retrieval]
    D --> E[Llama 3.2]
    E --> F[Context-Aware Response]
    F --> G[Oracle APEX Chatbot]
```
### MoM Knowledge Assistant – UI Mockup

![MoM Dashboard](screenshots/mom-dashboard-mockup.png)

*Conceptual UI design for the independent demo application.*

