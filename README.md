Read me:
# N8N Content Strategist Workflow (n8n)

## Overview
The n8n Content Strategist Workflow is an **n8n automation workflow** that processes an incoming query and gathers relevant social insights from multiple platforms. It extracts trends, discussions, and posts related to the query across X (Twitter), Reddit, and TikTok.

The workflow uses direct scraping for X (Twitter), and **Apify-based actors for Reddit and TikTok**, then consolidates the results and logs them into a Google Sheet.

---

## How It Works

When a query is received in via telegram bot, the workflow is triggered and runs three parallel data pathways:

---

### 1. X (Twitter) Pathway
- Receives the incoming query
- Scrapes X (Twitter) directly for posts, threads, hashtags, and discussions
- Extracts relevant tweets, engagement signals, and trending content
- Collects top results along with their URLs

---

### 2. Reddit Pathway (Apify)
- Receives the incoming query
- Uses apify actor to scrape Reddit data
- Extracts subreddit discussions, comments, and community insights
- Collects top relevant posts along with their URLs

---

### 3. TikTok Pathway (Apify)
- Receives the incoming query
- Uses apify actor to scrape TikTok content
- Extracts videos, captions, trends, and creator insights
- Collects top relevant results along with their URLs

---

## Data Aggregation
After all three pathways complete execution inside the n8n workflow:
- Results from X, Reddit, and TikTok are merged
- Only top-performing and relevant entries are selected
- Duplicate or low-quality results are filtered out
- Each entry includes:
  - Content snippet or insight
  - Source URL

---

## Logging System
- Final processed results are written to a Google Sheet via n8n
- Each incoming query is stored as a new row
- Each row contains:
  - Top results from X (Twitter)
  - Top results from Reddit (via Apify)
  - Top results from TikTok (via Apify)
  - Corresponding URLs for each result

---

## Purpose
This n8n workflow transforms real-time social media signals into structured insights by aggregating high-signal content from multiple platforms and storing them in a centralized Google Sheet for easy acces

