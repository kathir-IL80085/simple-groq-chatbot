# Simple Groq Chatbot

A conversational AI chatbot built with Python and LangChain that maintains 
memory across the conversation. Built using Groq's free API which runs 
Meta's LLaMA 3.3 model — one of the fastest and most capable open source 
LLMs available today.

## What it does
- Accepts user input and responds like a real chatbot
- Remembers everything said earlier in the conversation
- Demonstrates how LLMs process and maintain conversation history

## About the Model
This project uses **LLaMA 3.3 70B Versatile** by Meta, hosted on Groq's infrastructure.
Groq runs LLMs on their custom LPU (Language Processing Unit) chip which makes 
inference significantly faster than standard GPU setups. The API is free to use.

## Tech Stack
- Python
- LangChain — framework for building LLM applications
- Groq API — free, fast LLM inference
- LLaMA 3.3 70B Versatile — open source model by Meta, hosted on Groq

## How to Run
1. Open the notebook in Google Colab
2. Click the key icon on the left sidebar → Secrets
3. Add secret: name = `GROQ_API_KEY`, value = your key
4. Get free Groq API key at console.groq.com
5. Run all cells in order



