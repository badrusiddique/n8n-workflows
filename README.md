# n8n Workflows Collection

A collection of n8n automation workflows demonstrating various integrations and AI-powered solutions.

## Workflows

### Core Workflows

- **Edit Fields** - Basic workflow demonstrating field manipulation and OpenAI integration with manual triggers
- **HTTP Request** - Examples of HTTP operations (GET/POST) using the DummyJSON API
- **Error Handling** - Automated email notifications via Gmail when workflow errors occur

### AI-Powered Solutions

#### Customer Order Support
Automated customer order processing system that monitors Google Sheets for new orders and sends AI-generated email summaries using GPT-4.

**Features:**
- Google Sheets trigger for real-time monitoring
- OpenAI-powered order summary generation
- Automated Gmail notifications

#### Nike Earnings Chatbot
RAG (Retrieval Augmented Generation) chatbot for querying Nike earnings reports.

**Components:**
- **Loader**: Downloads PDFs from Google Drive and stores embeddings in Pinecone
- **Chatbot**: AI agent with vector store retrieval and Wikipedia integration for answering earnings-related questions

#### Operator Queue Assistant
Technical documentation chatbot for operator queue systems.

**Components:**
- **Loader**: Monitors Google Drive folder for new documentation and automatically indexes to Pinecone
- **Chatbot**: Expert AI assistant providing detailed technical support with conversational memory

## Technology Stack

- **n8n** - Workflow automation platform
- **OpenAI GPT** - Language models for AI responses
- **Pinecone** - Vector database for embeddings
- **Google Workspace** - Sheets, Drive, Gmail integrations
- **LangChain** - AI agent orchestration

## Getting Started

Import any workflow JSON file into your n8n instance. Configure credentials for:
- OpenAI API
- Google OAuth2 (Sheets, Drive, Gmail)
- Pinecone API (for vector store workflows)