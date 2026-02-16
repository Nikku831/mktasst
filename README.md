# Trading Influencer Discovery & Personalized Outreach Automation

An end-to-end **n8n automation workflow** that discovers trading influencers, analyzes their content using AI, and generates highly personalized outreach messages — while automatically tracking all activity in Google Sheets and an internal tracking table.

---

## 🚀 Overview

This workflow automates the entire influencer outreach pipeline for trading and finance niches:

1. Collects search criteria via a form  
2. Discovers influencers across multiple platforms  
3. Normalizes and deduplicates lead data  
4. Filters by minimum follower count  
5. Uses AI to analyze content & generate personalized outreach  
6. Saves enriched data to Google Sheets  
7. Logs tracking and error handling automatically  

Designed for scalable influencer partnerships for trading education and finance brands.

---

## 🧩 Workflow Architecture

### 1️⃣ Lead Discovery Form

User inputs:
- Lead Type (default: Trading Influencer 50K+ subscribers)
- Platforms (YouTube, Instagram, TikTok, LinkedIn, Web)
- Region (optional)
- Minimum Followers (default: 50,000)

---

### 2️⃣ Search & Discovery

The workflow uses:

- **Tavily API** → Deep web search  
- **Exa API** → Influencer & contact discovery  

Search queries are dynamically generated based on form inputs.

---

### 3️⃣ Data Processing

- Merge search results  
- Normalize lead schema  
- Deduplicate by email / LinkedIn / website  
- Filter by minimum follower count  
- Split leads for individual processing  

---

### 4️⃣ AI Enrichment Agent

Each lead is analyzed using an AI agent powered by:

- OpenRouter (GPT-4o-mini)

The AI generates:

- Alignment Score (1–10)  
- Content Style Analysis  
- Strategic Alignment Reason  
- Personalized Email Subject  
- 150–200 word Personalized Email  
- LinkedIn Connection Message (<300 characters)  
- 3 Custom Collaboration Ideas  
- Custom Banner/Thumbnail Concept  

Tone: Professional, value-driven, non-salesy.

Structured output validation ensures reliability.

---

### 5️⃣ Data Storage

#### Google Sheets

Appends enriched influencer data including:
- Contact info  
- AI score  
- Personalized outreach  
- Collaboration ideas  
- Timestamp  

#### Internal Tracking Table

Tracks:
- Status (Success / AI Failed / Sheets Failed / Error)  
- Email generated (Y/N)  
- LinkedIn message sent (Y/N)  
- Timestamp  
- Error logs  

---

## 📊 Data Output Fields

Each enriched lead contains:

- Name  
- Platform  
- Followers  
- Email  
- LinkedIn URL  
- Website  
- Niche  
- AI Alignment Score  
- Email Subject  
- Email Body  
- LinkedIn Message  
- Collaboration Ideas  
- Banner Concept  
- Content Style Analysis  
- Alignment Reason  
- Timestamp  

---

## ⚙️ Requirements

To run this workflow, you need:

- n8n instance (cloud or self-hosted)  
- Tavily API key  
- Exa API key  
- OpenRouter API key  
- Google Sheets OAuth2 connection  
- n8n Data Table enabled  

---

## 🎯 Use Cases

- Trading education platforms  
- Finance SaaS tools  
- Prop trading firms  
- Crypto projects  
- Market research brands  
- Community-driven trading ecosystems  

---

## 🧠 Key Benefits

- Fully automated influencer discovery  
- AI-personalized outreach at scale  
- Structured enrichment with validation  
- Built-in lead deduplication  
- Error-resilient logging system  
- Scalable and modular design  

---

## 🔄 How to Use

1. Import the JSON workflow into n8n.  
2. Connect required credentials (Tavily, Exa, OpenRouter, Google Sheets).  
3. Activate the workflow.  
4. Submit the Lead Discovery form.  
5. Monitor results in Google Sheets and Tracking Table.  

---

## 📈 Future Improvements (Optional Enhancements)

- Automatic email sending (Gmail/SMTP node)  
- LinkedIn automation integration  
- CRM integration (HubSpot, Pipedrive, etc.)  
- AI scoring threshold auto-filtering  
- Slack/Discord notifications for high-fit leads  


- Provide usage guide and future enhancement ideas
```
