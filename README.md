# AI in Life Sciences News Aggregator

Automated n8n workflows for aggregating and delivering the latest AI developments in life sciences, with special emphasis on PK/PD (pharmacokinetics/pharmacodynamics) modeling.

## Overview

This project uses Claude with specialized n8n skills and MCP server integration to build intelligent news aggregation workflows that:

- Monitor multiple sources (RSS feeds, APIs, preprint servers)
- Filter for AI + life sciences relevance
- Emphasize PK/PD modeling developments
- Deliver personalized digests via email, Slack, or database storage

## Key Features

### 📰 Multi-Source Aggregation
- **Academic Sources**: PubMed, arXiv, bioRxiv, medRxiv
- **Journals**: Nature, Science, PLOS, specialized pharma journals
- **News**: STAT News, FierceBiotech, pharmaceutical company press releases
- **Clinical**: ClinicalTrials.gov API for AI-powered trials

### 🎯 Intelligent Filtering
- Keyword-based relevance scoring
- PK/PD-specific emphasis (PBPK, population PK, neural ODE)
- Boolean logic for must-have vs nice-to-have terms
- Source credibility weighting
- Date-based prioritization

### 🤖 AI Enhancement (Optional)
- Automatic summarization with LLMs
- Content categorization
- Duplicate detection across sources
- Citation tracking and impact metrics

### 📧 Flexible Delivery
- Daily/weekly email digests
- Real-time Slack alerts for breaking developments
- Database archival (PostgreSQL, MongoDB)
- Custom webhooks for integration with other tools

## Focus Areas

### Primary Topics
- AI/ML in drug discovery and development
- **PK/PD Modeling** (special emphasis)
  - PBPK (physiological-based pharmacokinetic modeling)
  - Population pharmacokinetics
  - AI-enhanced exposure-response modeling
  - Neural ODEs and physics-informed neural networks
  - Digital twins and virtual patients
- Clinical trial optimization with AI
- AI in genomics, proteomics, and multi-omics
- Computational biology breakthroughs
- Regulatory AI applications in pharma

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure n8n Credentials
Edit `.mcp.json` and add your n8n instance URL and API key:
```json
{
  "N8N_API_URL": "https://your-workspace.app.n8n.cloud",
  "N8N_API_KEY": "your-api-key-here"
}
```

### 3. Restart Claude Code
Restart Claude Code to load the MCP server.

### 4. Start Building
Ask Claude to create your first workflow:
```
"Create a daily workflow that monitors PubMed for AI papers in
pharmacokinetics and sends me the top 5 papers each morning"
```

## Documentation

- **[QUICK_START.md](QUICK_START.md)** - Get started in 5 minutes
- **[SETUP.md](SETUP.md)** - Detailed setup and configuration
- **[CLAUDE.md](CLAUDE.md)** - Comprehensive documentation for Claude

## Example Workflows

### Daily AI + Life Sciences Digest
Aggregates from Nature, Science, and arXiv, filters for AI + life sciences, sends top 10 items daily.

### PK/PD Real-Time Monitor
Monitors PubMed hourly for "AI pharmacokinetics" and "PBPK modeling", sends immediate Slack alerts.

### Weekly Multi-Source Summary
Daily aggregation from multiple sources, stores in database, weekly email with top 20 items.

### AI-Enhanced Summarization
RSS trigger + OpenAI summarization + formatted Slack notifications with 2-sentence summaries.

### Clinical Trial AI Tracker
Polls ClinicalTrials.gov for trials mentioning AI/ML, weekly summary of new AI-powered trials.

## Data Sources

### Free APIs (No Key Required)
- arXiv preprint server
- bioRxiv/medRxiv (RSS feeds)
- Many journal RSS feeds

### APIs Requiring Keys
- PubMed/NCBI E-utilities (optional, increases rate limits)
- News API (100 requests/day free tier)
- OpenAI/Anthropic (for summarization)
- ClinicalTrials.gov (free but recommended to register)

### Web Scraping (Ethical Guidelines)
- Always respect robots.txt
- Use polite delays (1-5 seconds)
- Identify your bot in User-Agent
- Prefer APIs over scraping when available

## Project Structure

```
ai-in-lifesciences/
├── README.md           # This file
├── QUICK_START.md      # Quick start guide
├── SETUP.md            # Detailed setup instructions
├── CLAUDE.md           # Comprehensive documentation for Claude
├── package.json        # Node.js dependencies
├── .mcp.json           # MCP server configuration (add your credentials)
├── .gitignore          # Git ignore rules
└── node_modules/       # n8n-mcp server (installed via npm)
```

## Prerequisites

- Node.js 18+ (for running n8n-mcp server)
- Claude Code CLI
- n8n instance (cloud or local)
- n8n API credentials

## Skills & Tools

### n8n Skills (Auto-Installed in ~/.claude/skills/)
- n8n MCP Tools Expert
- n8n Workflow Patterns
- n8n Expression Syntax
- n8n Validation Expert
- n8n Node Configuration
- n8n Code JavaScript
- n8n Code Python

### Specialized Agents
- n8n Workflow Architect
- n8n Workflow Builder
- n8n Workflow Debugger
- API Integration Researcher
- n8n Workflow Explorer

## Best Practices

### ✅ Do
- Start with high-quality sources
- Implement strong keyword filtering
- Use relevance scoring to prioritize
- Deduplicate across sources
- Respect API rate limits
- Test email formatting on mobile
- Use polite delays for web scraping

### ❌ Don't
- Aggregate too many sources at once
- Skip filtering (causes information overload)
- Ignore API rate limits
- Scrape sites that prohibit it
- Hardcode API keys in workflows
- Skip error handling

## Common Keywords

### High Priority (PK/PD Emphasis)
- PBPK, pharmacokinetics, pharmacodynamics, PK/PD
- population pharmacokinetics, NONMEM, Monolix
- neural ODE, physics-informed neural networks
- drug discovery, drug development, dose optimization

### Medium Priority
- machine learning, deep learning, AI
- clinical trials, precision medicine
- genomics, proteomics, computational biology

### Exclusion Terms
- Consumer AI (chatbots, autonomous vehicles)
- Generic tech news without life sciences connection
- Patient-facing health apps (unless novel methodology)

## Resources

### n8n & Skills
- [n8n-mcp Server](https://github.com/czlonkowski/n8n-mcp)
- [n8n Skills](https://github.com/czlonkowski/n8n-skills)
- [n8n Documentation](https://docs.n8n.io)

### Life Sciences APIs
- [PubMed API](https://www.ncbi.nlm.nih.gov/books/NBK25501/)
- [arXiv API](https://arxiv.org/help/api/)
- [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api)
- [OpenAlex](https://docs.openalex.org/)
- [CrossRef](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)

### PK/PD Organizations
- [ISoP (International Society of Pharmacometrics)](https://www.go-isop.org/)
- [PAGE (Population Approach Group Europe)](https://www.page-meeting.org/)
- [ACoP (American Conference on Pharmacometrics)](https://www.go-acop.org/)

## Contributing

This project is designed for personal use. Feel free to adapt workflows for your specific needs and research interests.

## Security

- Never commit `.mcp.json` with real credentials
- Use n8n's credential manager for API keys
- Store sensitive data in environment variables
- Review `.gitignore` before committing

## License

ISC

## Support

For issues with:
- **n8n-mcp server**: https://github.com/czlonkowski/n8n-mcp/issues
- **n8n skills**: https://github.com/czlonkowski/n8n-skills/issues
- **n8n platform**: https://community.n8n.io/

---

**Ready to stay on top of AI developments in life sciences!** 🧬🤖📰
