# Simple Groq Chatbot

A conversational AI chatbot built with LangChain and Groq's free LLaMA 3.3 API. 
The bot maintains memory across the conversation — it remembers what you said earlier.

## Tech Stack
- Python
- LangChain
- Groq API (LLaMA 3.3 — free)

## How to Run

### Option 1 — Google Colab (recommended)
1. Open the notebook in Google Colab
2. Go to Secrets (key icon on left sidebar)
3. Add secret: name = `GROQ_API_KEY`, value = your Groq API key
4. Get free Groq API key at console.groq.com
5. Run all cells in order

## What I Learned
- How LLMs process conversation history
- How LangChain connects to LLM providers
- Why LLMs hallucinate when asked about recent events
- How memory works in chatbot applications

## Author
Kathiresh — BCA Graduate 2026, Chennai