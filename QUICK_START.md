# Quick Start Guide - AI in Life Sciences News Aggregator

## Prerequisites ✅

Before you can build news aggregation workflows, you need to configure your n8n credentials.

### 1. Get n8n API Key
- **n8n Cloud**: Settings → API → Generate API Key
- **Local n8n**: Start n8n, go to Settings → API → Generate API Key

### 2. Configure Credentials
Edit [.mcp.json](.mcp.json) and add your credentials:
```json
"N8N_API_URL": "https://your-workspace.app.n8n.cloud",
"N8N_API_KEY": "your-api-key-here"
```

### 3. Restart Claude Code
After saving `.mcp.json`, restart Claude Code to load the MCP server.

## How It Works

### The Team
You have access to specialized AI agents that work together:

1. **Architect Agent** - Designs news aggregation workflows using proven patterns
2. **Builder Agent** - Implements workflows incrementally (3-5 nodes at a time)
3. **Debugger Agent** - Diagnoses workflow issues with root cause analysis
4. **API Integration Researcher Agent** - Researches and documents API integrations (PubMed, arXiv, etc.)

### The Skills
7 skills activate automatically when working with n8n:
- n8n MCP Tools Expert (guides tool usage)
- n8n Workflow Patterns (2,653+ templates)
- n8n Expression Syntax (correct {{}} expressions)
- n8n Validation Expert (error resolution)
- n8n Node Configuration (operation-specific setup)
- n8n Code JavaScript (Code node development for filtering/scoring)
- n8n Code Python (Python Code nodes - rarely needed)

## Common Workflows for Life Sciences News

### Daily AI + Life Sciences Digest
```
Create a workflow that:
- Runs daily at 6 AM
- Fetches RSS from Nature Biotechnology, Science, and arXiv
- Filters for keywords: AI, machine learning, drug discovery, PK/PD
- Scores by relevance
- Sends top 10 items via email
```

### Real-Time PK/PD Alert System
```
Build a workflow that:
- Monitors PubMed for new papers on "AI pharmacokinetics" and "PBPK modeling"
- Checks every hour
- Sends immediate Slack alerts for papers with relevance score > 8
- Archives all matches in PostgreSQL
```

### Multi-Source Weekly Digest
```
Create a workflow that:
- Daily: Fetches from arXiv, bioRxiv, PubMed, STAT News
- Stores in database with keywords and scores
- Weekly: Queries database for top 20 items from past 7 days
- Formats as HTML email with summaries and links
```

### AI-Enhanced Paper Summarization
```
Build a workflow that:
- RSS trigger for arXiv computational biology
- Filters for PK/PD modeling keywords
- Uses OpenAI to generate 2-sentence summaries
- Sends formatted Slack notification with summary + link
```

### Clinical Trial AI Monitor
```
Create a workflow that:
- Polls ClinicalTrials.gov API daily
- Searches for trials mentioning "artificial intelligence" or "machine learning"
- Filters by therapeutic area (oncology, cardiology, etc.)
- Sends weekly summary of new AI-powered trials
```

## Best Practices for News Aggregation

### ✅ DO
- Start with a small set of high-quality sources
- Implement strong keyword filtering to avoid noise
- Use relevance scoring to rank items
- Deduplicate across sources (same paper on arXiv and bioRxiv)
- Test email formatting on mobile devices
- Respect API rate limits (PubMed: 3 req/sec without key, 10 with key)
- Cache results to minimize API calls
- Use polite delays (1-5 sec) when web scraping

### ❌ DON'T
- Aggregate too many sources at once (information overload)
- Skip filtering (you'll get irrelevant content)
- Ignore rate limits (APIs will block you)
- Scrape sites that prohibit it in robots.txt
- Hardcode API keys in workflows (use n8n credentials)
- Run resource-intensive workflows too frequently
- Skip error handling for API failures

## Two-Phase Development

### Phase 1: Architecture
Claude will invoke the **architect agent** to:
- Search for relevant news aggregation templates
- Design the multi-source integration strategy
- Plan keyword filtering and scoring logic
- Define validation checkpoints
- Create an incremental build strategy

### Phase 2: Implementation
Then the **builder agent** will:
- Implement the workflow step-by-step
- Validate after every 3-5 nodes
- Test with real RSS feeds and APIs
- Report progress at each milestone

## Example Session

```
You: "Build a daily workflow that monitors AI developments in PK/PD modeling
     from PubMed, arXiv, and bioRxiv, then emails me the top 5 papers"

Claude: "I'll create a comprehensive news monitoring workflow for PK/PD + AI papers.
        Let me clarify a few things first:

        1. What time should the daily digest run?
        2. What specific PK/PD keywords are most important? (PBPK, population PK, etc.)
        3. Should I include preprints from arXiv/bioRxiv or only peer-reviewed?
        4. Any specific email formatting preferences?"

You: "Run at 8 AM EST, focus on PBPK and population pharmacokinetics,
     include preprints, use clean HTML formatting with abstracts"

Claude: "Perfect! I'll orchestrate this in two phases:

        Phase 1: Architecture
        - Multi-source integration (PubMed API + arXiv RSS + bioRxiv RSS)
        - Keyword scoring (PBPK +3, population PK +3, AI +2, etc.)
        - Deduplication by DOI/title
        - Top 5 selection
        - HTML email template with abstracts

        Phase 2: Implementation
        - Build trigger and source fetching (validate)
        - Add filtering and scoring logic (validate)
        - Implement deduplication and ranking (validate)
        - Create email formatting (validate)
        - Test with current data

        [Invokes architect, then builder]

Claude: "Your PK/PD news workflow is ready! 🧬

        What was built:
        ✓ Schedule trigger: Daily at 8 AM EST
        ✓ PubMed API: Searches for '(PBPK OR population pharmacokinetics) AND (AI OR machine learning)'
        ✓ arXiv RSS: q-bio.QM category filtered for PK/PD keywords
        ✓ bioRxiv RSS: Pharmacology section with AI keywords
        ✓ Scoring system: PBPK (3 pts), AI/ML (2 pts), recent papers (1 pt bonus)
        ✓ Deduplication: By DOI and title similarity
        ✓ HTML email: Top 5 papers with titles, authors, abstracts, links

        Workflow ID: 456
        Status: Active
        First run: Tomorrow at 8 AM EST

        Would you like me to do a test run with today's data?"
```

## Common Workflow Patterns

### Pattern 1: Single RSS Feed Monitor
```
RSS Feed Trigger → Code (Filter Keywords) → IF (Score > 7) → Email/Slack
```
**Use for**: High-quality single source like Nature or Science

### Pattern 2: Multi-API Daily Digest
```
Schedule (Daily) → [HTTP Request (PubMed), HTTP Request (arXiv), HTTP Request (bioRxiv)]
→ Merge → Code (Filter + Score) → Sort → Limit (Top 10) → Email
```
**Use for**: Combining multiple APIs into one daily email

### Pattern 3: Real-Time Alert
```
RSS Feed Trigger → Code (Parse) → IF (Contains "PBPK" AND "AI") → Slack (Immediate)
```
**Use for**: Breaking news alerts on specific topics

### Pattern 4: AI Summarization Pipeline
```
Schedule → HTTP Request (API) → Code (Extract) → OpenAI (Summarize) → Email
```
**Use for**: Long papers that need AI-generated summaries

### Pattern 5: Archive + Digest
```
Hourly: RSS/API → Filter → PostgreSQL (Insert)
Weekly: Schedule → PostgreSQL (Query 7 days) → Format → Email
```
**Use for**: Building searchable archive + periodic summaries

## Life Sciences Keywords

### High-Priority Terms (3 points)
- PBPK, pharmacokinetics, pharmacodynamics, PK/PD
- population pharmacokinetics, NONMEM, Monolix
- neural ODE, physics-informed neural networks
- drug discovery, drug development

### Medium-Priority Terms (2 points)
- machine learning, deep learning, AI, artificial intelligence
- clinical trials, precision medicine
- genomics, proteomics, bioinformatics
- computational biology

### Exclusion Terms (filter out)
- consumer AI, autonomous vehicles, chatbots
- generic tech news without life sciences connection
- patient-facing health apps (unless novel methodology)

## Troubleshooting

### "MCP server not responding"
- Check `.mcp.json` configuration
- Verify API credentials are correct
- Restart Claude Code
- Ensure n8n instance is accessible

### "RSS feed not fetching"
- Verify RSS URL is valid (test in browser)
- Check if feed requires authentication
- Some sites block non-browser User-Agents
- Use HTTP Request node instead of RSS trigger

### "PubMed API rate limit"
- Default limit: 3 requests/second
- Get API key for 10 requests/second
- Add delay between requests
- Cache results to minimize calls

### "Email formatting broken"
- Test in multiple clients (Gmail, Outlook, mobile)
- Use HTML tables for layout (better compatibility)
- Inline CSS (external stylesheets often blocked)
- Keep it simple - avoid complex styling

### "Too many irrelevant results"
- Tighten keyword filtering
- Increase score threshold
- Add exclusion keywords
- Weight source credibility higher
- Review and refine keyword lists

## Data Sources Quick Reference

### RSS Feeds (Free, No Auth)
- **Nature Biotechnology**: https://www.nature.com/nbt.rss
- **Science**: https://www.science.org/action/showFeed?type=etoc&feed=rss&jc=science
- **bioRxiv Pharmacology**: https://www.biorxiv.org/rss/pharmacology
- **arXiv q-bio**: http://export.arxiv.org/rss/q-bio

### APIs (May Require Key)
- **PubMed**: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/
- **arXiv**: http://export.arxiv.org/api/query
- **ClinicalTrials.gov**: https://clinicaltrials.gov/api/v2/studies
- **CrossRef**: https://api.crossref.org/
- **OpenAlex**: https://api.openalex.org/

### Recommended Start: Simple PubMed + arXiv Workflow
```
Create a daily workflow that:
- Searches PubMed for "(machine learning OR AI) AND (pharmacokinetics OR drug discovery)"
- Fetches arXiv papers from cs.LG and q-bio categories
- Filters for life sciences keywords
- Sends email with top 10 papers
```

## Resources

- **Setup Guide**: [SETUP.md](SETUP.md)
- **Comprehensive Documentation**: [CLAUDE.md](CLAUDE.md)
- **PubMed API**: https://www.ncbi.nlm.nih.gov/books/NBK25501/
- **arXiv API**: https://arxiv.org/help/api/
- **n8n-mcp Server**: https://github.com/czlonkowski/n8n-mcp
- **n8n Skills**: https://github.com/czlonkowski/n8n-skills

## Quick Commands

```bash
# Check installed skills
ls ~/.claude/skills/

# View agent configurations
ls .claude/agents/

# Install dependencies
npm install

# Check n8n connection
# (Ask Claude: "Test connection to n8n MCP server")
```

---

**You're ready to build intelligent life sciences news aggregation workflows!** 🧬🤖📰

Just configure your credentials in [.mcp.json](.mcp.json) and start building!

**First Workflow Suggestion:**
"Create a simple daily workflow that monitors PubMed for papers on 'AI drug discovery' and emails me the top 5 papers each morning"
