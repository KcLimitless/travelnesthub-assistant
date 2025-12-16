# TravelNestHub Assistant

[![Deployed on Render](https://img.shields.io/badge/Deployed%20on-Render-blue)](https://travelnesthub.com)
[![Built with Flowise](https://img.shields.io/badge/Built%20with-Flowise-orange)](https://flowiseai.com)

An AI-powered multilingual conversational travel assistant designed to provide accurate, transparent, and context-aware responses for travel research, customer assistance, and question answering. Visit the live assistant at [TravelNestHub](https://travelnesthub.com).

## Table of Contents

- [About](#about)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Usage](#usage)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## About

TravelNestHub Assistant serves as an intelligent digital guide, leveraging Retrieval-Augmented Generation (RAG) with tool-based reasoning, conversational memory, multilingual speech-to-text, and automated follow-up generation. It is deployed on Render and integrated into the TravelNestHub platform.

![Chatflow Diagram](screenshots/chatflow2.png)

## Features

- **Multilingual Support**: Handles queries in multiple languages with speech-to-text capabilities.
- **RAG Architecture**: Grounds responses in a vector-based knowledge base for accuracy.
- **Conversational Memory**: Maintains context across interactions using buffer window memory.
- **Tool Integration**: Uses agents and retrievers for dynamic information retrieval.
- **Follow-Up Suggestions**: Generates relevant follow-up questions to enhance user experience.
- **Voice Input**: Supports voice queries via OpenAI Whisper.

## Architecture

### Knowledge Base & Retrieval

The assistant uses a vector-based system for reliable information retrieval:

- **Knowledge Base Creation**: Documents are split into chunks using Recursive Character Text Splitter.
- **Embeddings**: Chunks are embedded with OpenAI's text-embedding-3-small model.
- **Storage**: Embeddings are stored in Pinecone for efficient semantic search.

### How It Works

1. **Query Evaluation**: The Tool Agent assesses the user's intent.
2. **Retrieval**: If needed, the Retriever Tool fetches relevant chunks from Pinecone.
3. **Response Generation**: GPT-4o generates responses using retrieved context and conversation history.

### Workflow Overview

Key Flowise nodes include:

- **Tool Agent**: Central decision-maker for actions.
- **Buffer Window Memory**: Manages recent conversation context (size: 50).
- **Retriever Tool**: Fetches knowledge from the vector store.
- **Document Store**: Pinecone vector database.
- **ChatOpenAI**: GPT-4o for response generation.
- **Follow-Up Prompt Generator**: GPT-4o-mini for suggestions.
- **OpenAI Whisper**: Speech-to-text conversion.

![Speech-to-Text Integration](screenshots/speech-text.png)

### Design Philosophy

- Accuracy over speculation
- Transparency in information sourcing
- Clear separation of search, retrieval, and generation
- User trust through explainable answers

## Technology Stack

| Component          | Technology              |
|--------------------|-------------------------|
| Orchestration      | Flowise                 |
| Primary LLM        | GPT-4o                  |
| Follow-ups         | GPT-4o-mini             |
| Embeddings         | text-embedding-3-small  |
| Vector Database    | Pinecone                |
| Speech-to-Text     | OpenAI Whisper          |
| Memory             | Buffer Window (50)      |

## Usage

### Live Chatbot

Interact with the assistant on [TravelNestHub](https://travelnesthub.com) for:

- Travel assistance and guidance
- Flight and travel tool inquiries
- Affiliate booking process explanations
- Voice input and follow-up suggestions
- Multilingual conversations

### Demo (Backend)

For development and testing, view the Flowise chatflows at [Flowise Demo](https://flowiseai-automate.onrender.com/chatflows).

**Note**: This is for technical review; production experience is on TravelNestHub.com.

## Deployment

The assistant is deployed on Render. For local development or custom deployment:

1. Clone the repository.
2. Set up required API keys (OpenAI, Pinecone).
3. Import the chatflow JSON into Flowise.
4. Configure environment variables.
5. Deploy via Render or preferred platform.

Refer to Flowise documentation for detailed setup.

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch.
3. Submit a pull request with a clear description.

For major changes, open an issue first to discuss.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

