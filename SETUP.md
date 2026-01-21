# AI in Life Sciences News Aggregator - Setup Guide

This project is configured to build automated n8n workflows for aggregating AI news in the life sciences domain, with special emphasis on PK/PD modeling developments.

## What's Installed

### 1. n8n Skills (7 specialized skills)
Installed in `~/.claude/skills/`:
- **n8n-mcp-tools-expert** - Expert guide for using n8n-mcp MCP tools (HIGHEST PRIORITY)
- **n8n-workflow-patterns** - 5 proven architectural patterns with 2,653+ templates
- **n8n-expression-syntax** - Correct n8n expression writing
- **n8n-validation-expert** - Interpret and resolve validation errors
- **n8n-node-configuration** - Operation-aware node configuration
- **n8n-code-javascript** - JavaScript Code node development
- **n8n-code-python** - Python Code node development

These skills activate automatically when you work with n8n workflows.

### 2. n8n-mcp Server
Installed locally in `node_modules/n8n-mcp/`

Provides access to:
- **1,084 n8n nodes** (537 core + 547 community)
- **87% documentation coverage**
- **2,709 workflow templates**
- **2,646 real-world example configurations**

### 3. Specialized Agents
Located in `.claude/agents/`:
- **n8n-workflow-architect** - Designs news aggregation workflows
- **n8n-workflow-builder** - Implements workflows incrementally
- **n8n-workflow-debugger** - Root cause analysis for workflow issues
- **n8n-webhook-tester** - Automated webhook testing
- **n8n-workflow-explorer** - Template and pattern discovery
- **n8n-mcp-tester** - MCP tool testing and validation
- **api-integration-researcher** - API integration research (especially useful for PubMed, arXiv, etc.)

## Configuration Required

### Step 1: Get Your n8n API Credentials

#### For n8n Cloud:
1. Log into your n8n cloud account
2. Go to Settings → API
3. Generate a new API key
4. Copy your instance URL (e.g., `https://your-workspace.app.n8n.cloud`)

#### For Local n8n:
1. Start n8n locally: `npx n8n start`
2. Access n8n at `http://localhost:5678`
3. Go to Settings → API
4. Generate a new API key
5. Use URL: `http://localhost:5678`

### Step 2: Configure .mcp.json

Edit the [.mcp.json](.mcp.json) file and replace the placeholder values:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "node",
      "args": [
        "node_modules/n8n-mcp/dist/mcp/index.js"
      ],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "https://your-workspace.app.n8n.cloud",  // ← Replace this
        "N8N_API_KEY": "your-api-key-here"                       // ← Replace this
      }
    }
  }
}
```

**Important**: Keep your API key secure! Never commit `.mcp.json` with real credentials to version control.

### Step 3: Optional - Configure External API Keys

For advanced news aggregation workflows, you may want to obtain API keys from:

- **PubMed/NCBI**: https://www.ncbi.nlm.nih.gov/account/ (optional but increases rate limits)
- **News API**: https://newsapi.org/ (free tier: 100 requests/day)
- **OpenAI/Anthropic**: For AI-powered content summarization
- **SendGrid/Mailgun**: For reliable email delivery at scale

Store these in n8n's credential manager, not in workflow code.

### Step 4: Restart Claude Code

After configuring `.mcp.json`, restart Claude Code to load the MCP server.

## Verification

To verify everything is working, try these commands in Claude Code:

1. **Check Skills**: Ask "What n8n skills are available?"
2. **Test MCP Server**: Ask "Search for RSS and HTTP Request nodes"
3. **Browse Templates**: Ask "Show me workflow templates for news aggregation or RSS feeds"

## Usage Examples for Life Sciences News

### Create a Daily Digest Workflow
```
Build a workflow that:
- Runs daily at 6 AM
- Fetches RSS feeds from Nature, Science, and arXiv
- Filters for AI + life sciences keywords
- Ranks by relevance score
- Sends top 10 items via email
```

### Monitor PK/PD Developments
```
Create a workflow to monitor PubMed for new papers on:
- "AI pharmacokinetics"
- "machine learning PBPK"
- "deep learning drug dosing"
Send Slack alerts for high-relevance papers
```

### Aggregate from Multiple APIs
```
Build a workflow that combines:
- arXiv preprints (q-bio + cs.LG)
- bioRxiv new publications
- ClinicalTrials.gov AI trials
- STAT News pharma AI articles
Store in PostgreSQL database for weekly summaries
```

### AI-Enhanced Summarization
```
Create a workflow that:
- Fetches daily arXiv papers on computational biology
- Uses OpenAI to generate 2-sentence summaries
- Filters for PK/PD relevance
- Delivers formatted Slack notifications
```

## Project Structure

```
ai-in-lifesciences/
├── .mcp.json           # MCP server configuration (needs your credentials)
├── node_modules/       # n8n-mcp server installation
├── CLAUDE.md           # Comprehensive project documentation for Claude
├── SETUP.md            # This file
├── QUICK_START.md      # Quick start guide
└── package.json        # Node.js project configuration

Skills are installed globally in:
~/.claude/skills/       # 7 n8n skills
```

## Key Features for News Aggregation

### Multi-Source Integration
- RSS feed monitoring
- RESTful API polling (PubMed, arXiv, ClinicalTrials.gov)
- Web scraping for sites without APIs
- Social media monitoring (Twitter, LinkedIn)

### Intelligent Filtering
- Keyword-based relevance scoring
- Boolean logic (must-have + nice-to-have terms)
- Source credibility weighting
- Date-based prioritization
- AI-powered classification (optional)

### Content Enrichment
- Fetch full abstracts from PubMed
- Extract DOIs and citation counts
- Generate AI summaries
- Tag by category (PK/PD, drug discovery, genomics, etc.)

### Flexible Delivery
- Daily/weekly email digests
- Real-time Slack notifications
- Database archival (PostgreSQL, MongoDB)
- Custom webhooks for integration with other tools

### Smart Deduplication
- Track seen items by URL or title
- Cross-source duplicate detection
- Consolidate multiple mentions of same paper

## Life Sciences-Specific Workflow Patterns

### Pattern 1: PubMed Daily Monitor
Schedule → PubMed API Search → Filter by Keywords → Rank → Email/Slack

### Pattern 2: RSS Multi-Feed Aggregator
Schedule → HTTP Request (×N RSS feeds) → Merge → Deduplicate → Score → Top N → Email

### Pattern 3: AI-Powered Summary Pipeline
RSS Trigger → Extract Full Text → OpenAI Summarize → Format → Slack

### Pattern 4: Database Archive + Weekly Digest
Hourly: RSS/API → Filter → PostgreSQL Insert
Weekly: PostgreSQL Query → Aggregate → Email Summary

### Pattern 5: Real-Time Alert System
RSS Feed Trigger → Keyword Match (PK/PD + AI) → Immediate Slack Alert

## Safety Rules

⚠️ **CRITICAL**:
1. Never edit production workflows directly - always create a copy first
2. Test in development environment before going live
3. Respect API rate limits and robots.txt for web scraping
4. Never commit API keys to version control
5. Use n8n's credential manager for all sensitive data

⚠️ **Ethical Scraping**:
- Always check robots.txt before scraping
- Use polite delays (1-5 seconds) between requests
- Identify your bot in User-Agent headers
- Prefer APIs over scraping when available
- Cache aggressively to minimize requests

## Getting Help

- **Skills Documentation**: Check `n8n-skills/docs/` in the original project
- **Project Documentation**: [CLAUDE.md](CLAUDE.md) - comprehensive guide
- **n8n MCP Server**: https://github.com/czlonkowski/n8n-mcp
- **Skills Repository**: https://github.com/czlonkowski/n8n-skills
- **n8n Documentation**: https://docs.n8n.io

### Useful Resources for Life Sciences APIs
- **PubMed API Docs**: https://www.ncbi.nlm.nih.gov/books/NBK25501/
- **arXiv API Docs**: https://arxiv.org/help/api/
- **ClinicalTrials.gov API**: https://clinicaltrials.gov/data-api/api
- **OpenAlex API**: https://docs.openalex.org/
- **bioRxiv/medRxiv**: https://www.biorxiv.org/ (RSS feeds available)

## Next Steps

1. Configure your n8n credentials in [.mcp.json](.mcp.json)
2. Optionally obtain API keys for PubMed, News API, etc.
3. Restart Claude Code
4. Start building news aggregation workflows!

Example: "Create a daily workflow that monitors arXiv for AI papers in computational biology and sends me the top 5 most relevant papers each morning"

---

**Ready to build intelligent life sciences news aggregation workflows!** 🧬🤖
