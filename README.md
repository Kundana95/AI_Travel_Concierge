# AI Travel Concierge

A notebook-based AI travel assistant prototype focused on Bengaluru recommendations.

## What this prototype demonstrates

- Retrieval-Augmented Generation (RAG) over a Bengaluru places knowledge base.
- Vector retrieval with ChromaDB and embeddings.
- LLM-based response generation with LangChain.
- Agent/tool workflows for place discovery, nearby-location lookup, weather information, and hotel search.

## Notebooks

- `agent/week6.ipynb` — RAG pipeline, LLM integration, and agent/tool workflow.
- `agent/week5.ipynb` — hotel-search API experiment.

## Running in Google Colab

1. Open the notebook in Google Colab.
2. Add the required API credentials under **Secrets** (key icon) and enable notebook access.
3. For `agent/week6.ipynb`, add these secret names:
   - `GROQ_API_KEY`
   - `GOOGLE_MAP_API`
   - `OPENWEATHER_API_KEY`
   - `SERP_API_KEY`
4. For `agent/week5.ipynb`, add:
   - `RAPIDAPI_KEY`
5. Run the notebook cells in order.

Never paste credentials directly into notebook code, outputs, screenshots, or commits. If a credential was previously committed, revoke or rotate it with its provider; deleting it from the latest notebook does not remove it from Git history.

## Data

The Bengaluru places knowledge base is stored at `agent/bengaluru_places_rag.json`.

## Project scope

This repository contains exploratory notebooks and a prototype workflow. It is not a deployed production travel-booking service. Contributions in this repository include work on the notebook-based RAG pipeline and LLM integration.
