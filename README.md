# 📰 AI News Research Automation with n8n

> **AI-powered news intelligence pipeline for automated research, summarization, categorization, and LinkedIn content discovery.**

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?logo=n8n)](https://n8n.io/)
[![Claude](https://img.shields.io/badge/Claude-Haiku-black)](https://www.anthropic.com/)
[![GNews](https://img.shields.io/badge/GNews-News%20API-blue)](https://gnews.io/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Storage-34A853?logo=googlesheets)](https://www.google.com/sheets/about/)

## 🔎 Overview

Keeping up with AI news manually is time-consuming. This project turns a simple topic request into a structured research pipeline that discovers relevant articles, uses Claude to analyze them, extracts consistent JSON, stores the results in Google Sheets, ranks articles by **LinkedIn Worthiness**, and returns the top three stories.

The workflow is built as an API-style n8n automation: a POST request supplies the topic and requested article count, and the workflow returns the highest-scoring research results. fileciteturn14file0L2-L19 fileciteturn14file0L303-L395

---

## 🎯 Business Problem

AI professionals, marketers, researchers, and content teams often repeat the same manual process:

- Search across multiple news sources
- Open and review many articles
- Identify the most relevant stories
- Write short summaries
- Categorize the news
- Decide which stories are worth creating content about
- Record research in a spreadsheet

This creates **research overhead, inconsistent prioritization, and wasted time**.

### The solution

This automation acts as a lightweight **AI news research assistant** that converts raw news results into prioritized, structured intelligence.

**Instead of:**

`Search → Read → Summarize → Categorize → Decide → Record`

**The workflow provides:**

`Topic → Automated Research → AI Analysis → Structured Data → Ranking → Top 3 Results`

---

## 🌍 Real-World Applications

### 1. AI content research
Content creators can submit topics such as `AI agents`, `LLMs`, `generative AI`, or `AI startups` and receive an organized shortlist of relevant stories.

### 2. LinkedIn content discovery
Every article receives a **1–10 LinkedIn Worthiness Score**, allowing creators to prioritize stories with stronger professional-content potential.

### 3. Marketing & social-media intelligence
Marketing teams can use the output as an early-stage research layer for LinkedIn posts, newsletters, blogs, campaigns, and thought-leadership content.

### 4. Competitive & industry research
Companies can repeatedly research a topic and build a searchable archive containing sources, publication dates, summaries, categories, scores, and article URLs.

### 5. Research database automation
Google Sheets becomes a lightweight research database that can later feed dashboards, reporting systems, content workflows, or additional AI automations.

---

## 🏗️ Architecture

```text
                    ┌─────────────────────┐
                    │   Client / System   │
                    │  POST topic + count │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Webhook       │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │     GNews API       │
                    │   News Discovery    │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │     Split Out       │
                    │  Process Articles   │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │    Claude Haiku     │
                    │ AI Analysis Engine  │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │ JavaScript Parser   │
                    │ Structured JSON     │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │    Google Sheets    │
                    │ Research Repository │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │       Sort          │
                    │ Score: High → Low   │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │       Limit         │
                    │      Top 3          │
                    └──────────┬──────────┘
                               ▼
                    ┌─────────────────────┐
                    │ Respond to Webhook  │
                    └─────────────────────┘
```

The source workflow defines this exact node sequence and connections. fileciteturn14file0L303-L395

---

## ⚙️ Workflow Components

| # | Component | Responsibility |
|---|---|---|
| 01 | **Webhook** | Receives topic and requested article count |
| 02 | **GNews API** | Searches for relevant news articles |
| 03 | **Split Out** | Processes each article independently |
| 04 | **Claude Haiku** | Summarizes, categorizes, and scores each article |
| 05 | **JavaScript** | Parses AI output into predictable JSON |
| 06 | **Google Sheets** | Persists structured research data |
| 07 | **Sort** | Ranks articles by LinkedIn Score |
| 08 | **Limit** | Selects the top three articles |
| 09 | **Respond to Webhook** | Returns the final prioritized results |

---

## 🤖 AI Intelligence Layer

Claude receives the article title, source, publication date, URL, description, and content. It is instructed to produce a concise summary, select exactly one category, and assign a LinkedIn Worthiness Score from 1–10. fileciteturn14file0L84-L95

### Output schema

```json
{
  "title": "Article title",
  "source": "News source",
  "published_date": "2026-08-25T00:00:00Z",
  "summary": "2-3 sentence summary",
  "category": "AI Research",
  "linkedin_score": 8,
  "article_url": "https://example.com/article"
}
```

### Supported categories

- **AI Product**
- **AI Research**
- **Funding**
- **Open Source**
- **Business**

These categories and the scoring requirement are defined by the supplied workflow. fileciteturn14file0L89-L95

---

## 📊 Research Output

The automation stores the following fields in Google Sheets:

| Field | Purpose |
|---|---|
| **Title** | Article headline |
| **Source** | Publisher/source |
| **Published Date** | Publication timestamp |
| **Category** | AI Product / Research / Funding / Open Source / Business |
| **Summary** | AI-generated 2–3 sentence summary |
| **LinkedIn Score** | Content-priority score from 1–10 |
| **Article URL** | Original article reference |

The field mappings are defined directly in the workflow. fileciteturn14file0L134-L145

---

## 🚀 API Usage

### Request

**Method:** `POST`

**Webhook path:** `/ai-news`

Example payload:

```json
{
  "topic": "AI agents",
  "articles": 5
}
```

The workflow reads `body.topic` for the news query and `body.articles` for the requested article count. fileciteturn14file0L23-L45

### Processing

1. Search GNews for the requested topic.
2. Split the returned article collection.
3. Analyze each article with Claude.
4. Parse the AI response into structured JSON.
5. Append the result to Google Sheets.
6. Sort by LinkedIn Score descending.
7. Keep the top 3.
8. Return the prioritized results through the webhook.

---

## 🛠️ Technology Stack

| Technology | Role |
|---|---|
| **n8n** | Workflow orchestration |
| **GNews API** | News discovery |
| **Claude Haiku** | Article intelligence and summarization |
| **JavaScript** | JSON parsing and transformation |
| **Google Sheets** | Research storage |
| **Webhook / HTTP** | API-style input/output |

The source workflow uses `claude-haiku-4-5-20251001`. fileciteturn14file0L73-L77

---

## 📁 Repository Structure

```text
Build-an-Ai-News-Research-Automation-with-n8n-workflow/
│
├── n8n-workflow.json       # Importable n8n workflow
├── README.md               # Documentation
├── .gitignore              # Local secret/config protection
└── LICENSE                 # Project license
```

---

## 🔧 Setup

### 1. Import the workflow

Download `n8n-workflow.json` and import it into your n8n instance.

### 2. Configure GNews

Create a GNews account and connect your API key to the HTTP Request node. The supplied project documentation uses the GNews search endpoint and `apikey` query parameter. fileciteturn14file0L408-L414

Replace:

```text
YOUR_GNEWS_API_KEY
```

with your own credential.

### 3. Configure Claude

Connect your Anthropic credential to the Claude node. The source project specifies Claude Haiku `claude-haiku-4-5-20251001`. fileciteturn14file0L415-L423

### 4. Configure Google Sheets

Create your own spreadsheet, connect your Google Sheets credential, and replace the placeholder sheet ID.

---

## 🔐 Security

The public workflow intentionally contains placeholders instead of live credentials.

**Never commit:**

- API keys
- OAuth tokens
- private credentials
- private spreadsheet IDs/access details
- production secrets

The supplied PDF contained account-specific values; those have been sanitized for public portfolio use. fileciteturn14file0L113-L132

---

## 💼 Portfolio Value

This project demonstrates an end-to-end **AI automation and data-intelligence pipeline**, not simply an API connection.

### Skills demonstrated

- AI workflow engineering
- n8n automation
- LLM integration
- Prompt engineering
- API integration
- Structured output handling
- JavaScript data transformation
- Data persistence
- Ranking and prioritization logic
- Webhook/API design
- Content intelligence
- Business process automation

### Business value

The core value is reducing repetitive research work and converting unstructured news into **actionable, prioritized information** that can support content and research decisions.

---

## 🔮 Production Roadmap

Potential next-stage improvements:

- [ ] Scheduled daily/weekly news monitoring
- [ ] Duplicate article detection
- [ ] Source-quality scoring
- [ ] Sentiment analysis
- [ ] Automatic LinkedIn post generation
- [ ] Slack / Telegram / email alerts
- [ ] Dashboard visualization
- [ ] Database storage
- [ ] Retry and error-monitoring branches
- [ ] Multi-language research
- [ ] Human approval before publishing

---

## 📚 Source & Documentation

This repository is based on the supplied project PDF, which contains the workflow JSON, node configuration, AI prompt, Google Sheets mapping, sorting/limit logic, webhook flow, and API setup instructions. fileciteturn14file0L2-L19 fileciteturn14file0L303-L395

---

## 👨‍💻 Author

**Angkon Biswas**  
*AI Automation & AI Agent Specialist*

🔗 **GitHub:** [@angkonbiswas](https://github.com/angkonbiswas)  
🔗 **Project Repository:** [AI News Research Automation with n8n](https://github.com/angkonbiswas/Build-an-Ai-News-Research-Automation-with-n8n-workflow)

---

⭐ If this project helped you, consider starring the repository.

> **From raw news → AI research → structured intelligence → prioritized content opportunities.** 🚀
