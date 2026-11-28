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
Project Workflow

1. Meeting Data Entry: Users enter meeting information, discussion points, task updates, and completion status through the Oracle APEX application.

2. Embedding Generation: The Vectorize Data process generates embeddings using the Nomic embedding model.

3. Vector Storage: Generated embeddings are stored in Oracle AI Vector Search for semantic retrieval.

4. Context Retrieval: When a user submits a question, relevant meeting information is retrieved using vector similarity search.

5. AI Response Generation: Llama 3.2 uses the retrieved context to generate relevant, context-aware responses.

6. Chatbot Interaction: Users receive answers through the Oracle APEX AI Assistant.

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
Future Enhancements

- Improve semantic search accuracy and relevance.
- Add source references to chatbot responses.
- Maintain conversation history for better user experience.
- Introduce advanced filtering by meeting date, category, and task status.
- Explore additional AI capabilities for meeting insights and action-item analysis.

### MoM Knowledge Assistant – UI Mockup


![MoM Dashboard](/mom-dashboard-mockup.png)

*Conceptual UI design for the independent demo application.*

