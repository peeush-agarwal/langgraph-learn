# Langgraph learning

This repository contains code and resources for learning and experimenting with Langgraph, a framework for building applications with language models.

## Setup dev env

1. `uv init --bare`
1. `uv add python-dotenv ipykernel langgraph langsmith langchain[google-genai] langchain-tavily`
1. Copy `.env.example` to `.env` and fill in the required environment variables.

## LangGraph tutorials

1. [Basic chatbot](tutorials/01-basic-chatbot.ipynb): Build a basic chatbot.
1. [Add tools](tutorials/02-add-tools.ipynb): Add tools to the chatbot.
1. [Add memory](tutorials/03-add-memory.ipynb): Add memory to the chatbot.
1. [Add human-in-the-loop controls](tutorials/04-add-hitl-controls.ipynb): Add human-in-the-loop controls to the chatbot.
1. [Customize state](tutorials/05-customize-state.ipynb): Customize the application state to add complex behavior.
