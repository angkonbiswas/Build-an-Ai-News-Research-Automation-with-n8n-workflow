# 📰 AI News Research Automation with n8n

An AI-powered news research workflow that automatically collects news for a requested topic, analyzes each article with Claude, summarizes and categorizes the results, scores them for LinkedIn-worthiness, stores the research in Google Sheets, and returns the highest-scoring articles.

> Built with **n8n + GNews API + Claude Haiku + Google Sheets**.

## 🎯 What problem does it solve?

AI professionals, content creators, researchers, marketers, and social-media teams often spend a significant amount of time manually:

- searching multiple news sources
- opening and reading many articles
- deciding which stories are actually useful
- writing short summaries
- categorizing stories
- identifying which stories are worth turning into LinkedIn content
- maintaining a research spreadsheet

This automation turns that repetitive research process into a single workflow.

## 🌍 Real-world use cases

### 1. AI content research
A content creator can submit a topic such as AI agents, generative AI, LLMs, or AI startups and receive a structured shortlist of relevant stories.

### 2. LinkedIn content discovery
The workflow gives every analyzed article a **LinkedIn Worthiness Score from 1–10**, helping a creator prioritize stories that may be more useful for professional content.

### 3. Marketing and social-media teams
Teams can use the research output as an early-stage content discovery pipeline before writing posts, newsletters, or campaign content.

### 4. Competitive and industry research
A company can repeatedly query a topic and build a searchable archive of summaries, categories, publication dates, sources, scores, and article URLs.

### 5. Personal AI news dashboard
The Google Sheet becomes a lightweight research database that can later power dashboards, reports, newsletters, or additional automations.

## ⚙️ How the automation works

```text
Webhook
   ↓
Fetch News from GNews
   ↓
Split Articles
   ↓
Claude AI Analysis
   ↓
Parse Structured JSON
   ↓
Store in Google Sheets
   ↓
Sort by LinkedIn Score
   ↓
Keep Top 3
   ↓
Return Results
```

## 🔍 Workflow breakdown

| Step | Node | Purpose |
|---|---|---|
| 1 | Webhook | Receives the research topic and requested article count |
| 2 | HTTP Request | Fetches matching news from GNews API |
| 3 | Split Out | Processes each article separately |
| 4 | Message a model | Uses Claude Haiku to analyze each article |
| 5 | Code in JavaScript | Converts the model response into structured JSON |
| 6 | Append row in sheet | Stores the research in Google Sheets |
| 7 | Sort | Sorts articles by LinkedIn Worthiness Score in descending order |
| 8 | Limit | Selects the top 3 results |
| 9 | Respond to Webhook | Returns the final research results |

The source workflow defines five categories: **AI Product, AI Research, Funding, Open Source, and Business**. fileciteturn14file0L84-L95

## 🤖 AI analysis

Claude is instructed to produce:

- article title
- source
- published date
- 2–3 sentence summary
- one category
- LinkedIn Worthiness Score (1–10)
- article URL

The model used in the source workflow is **claude-haiku-4-5-20251001**, selected for fast and cost-effective summarization. fileciteturn14file0L73-L99 fileciteturn14file0L415-L423

## 📊 Output structure

The workflow stores these fields in Google Sheets:

```text
Title
Source
Published Date
Category
Summary
LinkedIn Score
Article URL
```

These mappings are defined directly in the workflow JSON. fileciteturn14file0L134-L145

## 🚀 Example request

The webhook expects a POST request containing a topic and article count. The workflow reads them as:

```json
{
  "topic": "AI agents",
  "articles": 5
}
```

The source workflow uses `body.topic` for the GNews query and `body.articles` to control the requested article count. fileciteturn14file0L23-L45

## 📦 Repository contents

```text
.
├── n8n-workflow.json   # Importable n8n workflow
├── README.md           # Project documentation
├── .gitignore          # Prevents local secrets/config from being committed
└── LICENSE             # Project license
```

## 🛠️ Tech stack

- **n8n** — workflow automation
- **GNews API** — news discovery
- **Claude Haiku** — AI article analysis and summarization
- **JavaScript** — structured output parsing
- **Google Sheets** — research storage
- **Webhook / HTTP** — workflow input and output

## 🔧 Setup

### 1. Import the workflow

Download `n8n-workflow.json` and import it into your n8n instance.

### 2. Configure GNews

Create a GNews account and add your API key to the **HTTP Request** node. The source instructions use the GNews search endpoint and an `apikey` query parameter. fileciteturn14file0L24-L45 fileciteturn14file0L408-L414

In the repository workflow, the key is intentionally replaced with:

```text
YOUR_GNEWS_API_KEY
```

This keeps the public repository from exposing a live API secret.

### 3. Configure Claude

Connect your Anthropic/Claude credential in the **Message a model** node. The source document specifies Claude Haiku `claude-haiku-4-5-20251001`. fileciteturn14file0L73-L77

### 4. Configure Google Sheets

Create or select a spreadsheet and connect your Google Sheets credential. Replace the placeholder sheet ID in the workflow with your own spreadsheet.

The workflow appends the AI-generated research to the sheet before sorting and selecting the top three results. fileciteturn14file0L113-L145 fileciteturn14file0L254-L287

## 🔐 Security note

The PDF supplied with the project contained an API key and account-specific configuration. Those values are **not committed here**. The public workflow uses placeholders so users can configure their own credentials safely.

Never commit:

- API keys
- OAuth tokens
- private credentials
- personal account IDs
- private spreadsheet access details

## 💡 Why this project is valuable

This project demonstrates more than a simple API integration. It shows an end-to-end **AI automation pipeline**:

**Input → Data Collection → AI Reasoning → Structured Data → Storage → Ranking → Decision Support → API Response**

That makes it a strong portfolio project for demonstrating skills in:

- AI automation
- n8n workflow engineering
- LLM integration
- prompt engineering
- API integration
- structured JSON handling
- data pipelines
- content intelligence
- business process automation

## 🔮 Future improvements

Potential production upgrades include:

- scheduled daily news monitoring
- duplicate article detection
- source-quality scoring
- sentiment analysis
- automatic LinkedIn post generation
- email/Slack/Telegram alerts
- dashboard visualization
- database storage instead of a spreadsheet
- retry and error-monitoring workflows
- multi-language research
- human approval before publishing content

## 📄 Workflow source

The workflow JSON and behavior documented in this repository are based on the supplied project PDF. The PDF contains the complete n8n node structure, connections, AI prompt, Google Sheets mappings, sorting/limit logic, and API setup guidance. fileciteturn14file0L2-L19 fileciteturn14file0L303-L395

---

### 👨‍💻 Author

**Angkon Biswas**  
AI Automation & AI Agent Specialist

If you find this project useful, consider giving the repository a ⭐.
