# AI Voice Customer Support Agent

## Overview

This project is an intelligent voice-enabled customer support assistant built using the OpenAI SDK. It answers user questions by searching a custom knowledge base created from documentation websites and delivers responses in both text and natural-sounding speech.

The system automatically collects documentation, converts it into searchable vector embeddings, retrieves the most relevant information, and generates accurate responses using GPT-4o. Voice replies are synthesized using OpenAI's Text-to-Speech (TTS) models, creating an interactive customer support experience.

## Features

### Documentation Knowledge Base

* Automatically crawls documentation websites using Firecrawl.
* Extracts and organizes content while preserving document structure.
* Stores indexed documents in a Qdrant vector database.
* Generates semantic embeddings with FastEmbed for efficient information retrieval.

### AI-Powered Support Assistant

* Answers user questions based on the indexed documentation.
* Retrieves contextually relevant information through semantic search.
* Produces clear, accurate, and concise responses using GPT-4o.
* Reduces hallucinations by grounding responses in the knowledge base.

### Voice Response Generation

* Converts AI-generated answers into realistic speech.
* Supports multiple OpenAI TTS voices for personalized interactions.
* Produces smooth and natural audio with appropriate pacing and pronunciation.

### Interactive Web Interface

* User-friendly Streamlit dashboard.
* Sidebar for API configuration and system settings.
* Real-time query processing and response generation.
* Integrated audio player with playback and download support.
* Progress indicators during document indexing and response generation.

## System Workflow

### 1. Documentation Collection

* Enter the URL of the documentation website.
* Firecrawl scans the pages and extracts relevant content.

### 2. Knowledge Base Construction

* Clean and preprocess the collected documents.
* Generate vector embeddings using FastEmbed.
* Store embeddings and metadata in the Qdrant vector database.

### 3. Semantic Retrieval

* Convert the user's question into an embedding.
* Search the vector database for the most relevant documentation.
* Retrieve supporting context for answer generation.

### 4. AI Response Generation

* GPT-4o processes the retrieved documentation.
* Generate an informative and context-aware response.

### 5. Voice Synthesis

* Convert the generated text into speech using OpenAI TTS.
* Play the audio directly within the application or download it for later use.

## Technologies Used

* Python
* OpenAI SDK
* GPT-4o
* OpenAI Text-to-Speech (TTS)
* Streamlit
* Firecrawl
* Qdrant Vector Database
* FastEmbed

## Requirements

Before running the application, configure the following credentials:

* OpenAI API Key
* Firecrawl API Key
* Qdrant Cloud URL
* Qdrant API Key

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

Launch the application with:

```bash
streamlit run ai_voice_agent_docs.py
```

## Supported Voices

The application supports multiple OpenAI TTS voices, including:

* Alloy
* Ash
* Ballad
* Coral
* Echo
* Fable
* Nova
* Onyx
* Sage
* Shimmer
* Verse

## Results

The application provides an end-to-end AI customer support solution by transforming documentation into a searchable knowledge base and enabling users to interact through both text and voice. Combining semantic search, GPT-4o reasoning, and natural speech synthesis creates an intuitive support experience suitable for technical documentation, product manuals, internal knowledge systems, and customer service applications.
