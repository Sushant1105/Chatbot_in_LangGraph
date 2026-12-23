# LangGraph Chatbot

A conversational AI chatbot built using LangGraph and LangChain. This project explores stateful conversational workflows and the fundamentals of building AI applications using graph-based architectures.

## Overview

This chatbot uses LangGraph to manage conversation flow and maintain conversational state while interacting with a Large Language Model (LLM).

## Features

- Interactive conversational chatbot
- LLM integration using LangChain
- Graph-based workflow using LangGraph
- Conversation state management
- Context-aware responses

## Tech Stack

- Python
- LangGraph
- LangChain
- Large Language Models (LLMs)
- Groq

## Project Architecture

The chatbot follows a graph-based workflow:

1. User submits a message.
2. The message is passed to the LangGraph workflow.
3. The chatbot node processes the input using the LLM.
4. The response is returned to the user.
5. Conversation state is maintained according to the implemented state configuration.

## Project Structure

Update this section according to your actual folders and filenames.

```text
LangGraph-Chatbot/
├── chatbot.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd LangGraph-Chatbot
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure environment variables if required by your LLM provider.

5. Run the chatbot:

```bash
python chatbot.py
```

## Learning Outcomes

- Understanding LangGraph fundamentals
- Building graph-based AI workflows
- Working with LLMs through LangChain
- Managing conversational state
- Developing conversational AI applications

## Future Improvements

- Add persistent conversation memory
- Integrate tool calling
- Implement streaming responses
- Add a web-based chatbot interface

## Author

Built as part of my Agentic AI learning journey using LangGraph.
