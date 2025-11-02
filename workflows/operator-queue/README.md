# Assist Queue Chatbot

An AI-powered chatbot workflow for researching and learning about Operator Queue documentation.

## Overview

This n8n workflow creates an intelligent assistant that helps technical professionals understand operator queue systems through interactive conversation. The chatbot uses RAG (Retrieval Augmented Generation) to provide accurate, documentation-grounded responses.

## Components

- **Chat Trigger**: Initiates conversations when messages are received
- **AI Agent**: Orchestrates the chatbot logic with a specialized system prompt
- **OpenAI GPT-4o-mini**: Powers natural language understanding and generation
- **Pinecone Vector Store**: Stores and retrieves operator queue documentation
- **OpenAI Embeddings**: Converts text to vector representations (512 dimensions)
- **Buffer Window Memory**: Maintains conversation context

## Features

- Technical documentation Q&A
- Architecture and implementation guidance
- Code examples and configuration help
- Best practices and troubleshooting
- Context-aware conversation with memory

## Setup Requirements

- n8n instance with AI/LangChain nodes
- OpenAI API credentials
- Pinecone account with `n8n-assist-queu` index

## Usage

1. Import workflow into n8n
2. Configure OpenAI and Pinecone credentials
3. Activate the workflow
4. Start chatting to explore operator queue documentation

## Status

Workflow Status: `inactive`
