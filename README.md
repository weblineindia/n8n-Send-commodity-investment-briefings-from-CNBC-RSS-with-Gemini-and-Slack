## Quick Overview

This workflow pulls commodity-related headlines from the CNBC RSS feed, filters and ranks the most relevant items, uses Google Gemini to generate an actionable commodity investment briefing, and posts the briefing to a Slack channel with error notifications if the RSS fetch or AI step fails.

## How it works

1. Runs manually and reads the latest items from the CNBC News RSS feed.
2. Extracts the key fields (title, link, description, date) and removes duplicate articles by title.
3. Filters for commodity and macro keywords (for example oil, crude, gold, inflation), excludes blacklisted terms, and assigns a relevance score to each remaining item.
4. Sorts the news by score, keeps the top three articles, and combines them into a single text block for analysis.
5. Sends the combined news to Google Gemini to generate a daily briefing with key drivers, market impact, investor actions, and supporting commodity price/trend data.
6. Formats the Gemini output and posts it to a selected Slack channel, or sends a Slack alert if the RSS feed fetch or Gemini request errors.

## Requirements to Use This Workflow

- [**n8n account** (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)
- **Google Gemini API** credentials for AI-powered market analysis
- **Slack** account and OAuth credentials for posting investment briefings and error notifications
- Internet access to retrieve the latest news from the **CNBC RSS feed**
- Basic understanding of **n8n workflows** for customization and deployment

## Setup

1. Add a Google Gemini (Google PaLM) API credential and select the model you want to use.
2. Add a Slack OAuth credential and choose the channel where the briefing and error alerts should be posted.
3. Confirm the CNBC RSS feed URL is correct and customize the keyword/blacklist lists and scoring logic to match the commodities you track.
4. Replace the manual trigger with a Schedule trigger if you want the briefing to run automatically (for example daily each morning).

## Need Help?

If you need assistance setting up this workflow, customizing it for your investment strategy, or building advanced AI-powered automation, our team at **WeblineIndia** is here to help.

We can assist you with:

- Workflow setup and customization
- AI-powered investment and market intelligence automation
- Google Gemini integration and prompt optimization
- Slack and third-party API integrations
- RSS feed customization and advanced filtering
- Enterprise-grade automation and scalable workflow development

**Useful Resources:**

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/

Our experts can help you build, customize, and scale intelligent automation workflows tailored to your business requirements.
