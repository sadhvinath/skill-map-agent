## Skill-to-Career Mapping Agent

A Streamlit app where a LangChain agent researches demand for a skill and finds related job openings.

## Features
- Researches industry demand and trends using web search
- Fetches job openings for a skill and location, with apply links
- Combines the findings into a readable summary

## Tech Stack
Python, LangChain, Gemini 2.5 Flash, Tavily Search, JSearch API (RapidAPI), Streamlit

## How It Works
1. Enter a skill and location
2. The agent has two tools: Tavily web search and `search_jobs`
3. Gemini decides which tools to call and writes the answer

## Setup
Set these environment variables: `GOOGLE_API_KEY`, `tavily_key`, `RAPIDAPI_KEY`

    pip install -r requirements.txt
    streamlit run app.py

## Limitations
- Job search is currently set to India
- Results depend on third-party APIs

## Author
Sadhvi Mogulla
