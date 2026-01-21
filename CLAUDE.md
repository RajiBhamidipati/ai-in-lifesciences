# AI in Life Sciences News Aggregator - Claude Documentation

## Project Overview

This project enables AI-assisted creation of automated workflows to aggregate, filter, and deliver the latest AI news and developments in the life sciences domain using n8n workflows with Claude and specialized tooling.

**Purpose**: Build production-ready n8n workflows to monitor, aggregate, and deliver AI news in life sciences
**Target Environment**: n8n cloud instance
**Focus Areas**:
- AI developments in drug discovery
- PK/PD (Pharmacokinetics/Pharmacodynamics) modeling with AI
- Machine learning in clinical trials
- AI in genomics and proteomics
- Computational biology breakthroughs
- Regulatory AI applications in pharma
**Approach**: Intelligent, exploratory workflow design leveraging RSS feeds, APIs, and web scraping

---

## Environment & Capabilities

### MCP Server: czlonkowski/n8n-mcp
Source: https://github.com/czlonkowski/n8n-mcp

**Available Resources:**
- **1,084 n8n nodes** (537 core + 547 community)
- **87% documentation coverage** from official n8n docs
- **2,709 workflow templates** with complete metadata
- **2,646 real-world example configurations** from popular templates

**Configuration Requirements:**
```
N8N_API_URL: [n8n cloud instance URL]
N8N_API_KEY: [authentication token]
MCP_MODE: "stdio"
```

**MCP Tool Categories:**
1. **Documentation Tools** (no auth required)
   - Node search and filtering
   - Property validation and schema inspection
   - Template discovery and exploration

2. **Workflow Management Tools** (requires API credentials)
   - Create new workflows
   - Update existing workflows
   - Execute workflows
   - Manage workflow configurations

### Skills: czlonkowski/n8n-skills
Source: https://github.com/czlonkowski/n8n-skills

**7 Specialized Skills Available:**

1. **n8n MCP Tools Expert** ⭐ HIGHEST PRIORITY
   - Primary guide for all MCP server interactions
   - Teaches proper tool selection and parameter formatting
   - Use FIRST when working with MCP tools

2. **n8n Workflow Patterns**
   - 5 core architectural patterns: webhook processing, HTTP API integration, database operations, AI workflows, scheduled automation
   - Access to 2,653+ real n8n templates
   - Practical connection guidance

3. **n8n Expression Syntax**
   - Correct `{{}}` expression writing
   - Core variables: `$json`, `$node`, `$now`, `$env`
   - Critical knowledge: Webhook data is under `$json.body`

4. **n8n Validation Expert**
   - Interpret and resolve validation errors
   - Handle false positives
   - Understand auto-sanitization behavior

5. **n8n Node Configuration**
   - Operation-aware configuration guidance
   - Property dependencies
   - AI connection types for agent workflows

6. **n8n Code JavaScript**
   - JavaScript in Code nodes
   - Data access patterns
   - Correct return format: `[{json: {...}}]`
   - Built-in functions like `$helpers.httpRequest()`

7. **n8n Code Python**
   - Python in Code nodes (use JavaScript for 95% of cases)
   - Important: No external libraries (requests, pandas) available

---

## Life Sciences News Workflow Architecture

### Primary Use Cases

1. **Daily News Digest Workflows**
   - Aggregate news from multiple sources
   - Filter by relevance (AI + life sciences keywords)
   - Rank by importance/impact
   - Deliver via email, Slack, or database storage

2. **PK/PD Modeling News Tracker**
   - Monitor specific publications and preprint servers
   - Track mentions of: PBPK modeling, population PK, AI-enhanced PK/PD
   - Alert on breakthrough methodologies
   - Track regulatory guidance updates

3. **Clinical Trial AI Developments**
   - Monitor ClinicalTrials.gov API
   - Track AI/ML mentions in trial protocols
   - Identify trends in AI adoption
   - Geographic and therapeutic area analysis

4. **Research Paper Aggregator**
   - RSS feeds from: Nature, Science, PLOS, arXiv (q-bio, cs.LG)
   - PubMed API integration
   - bioRxiv/medRxiv preprint monitoring
   - Keyword filtering and relevance scoring

5. **Regulatory & Industry News**
   - FDA guidance on AI/ML in medical devices
   - EMA digital health initiatives
   - Pharma company AI announcements
   - Venture capital funding in AI health tech

---

## Data Sources & Integration Points

### RSS Feeds
- **Nature Biotechnology**: RSS + API
- **Science Translational Medicine**: RSS
- **PLOS Computational Biology**: RSS
- **arXiv** (cs.LG, q-bio): API
- **bioRxiv/medRxiv**: RSS by subject

### APIs
- **PubMed/NCBI E-utilities**: Search and fetch articles
- **CrossRef**: DOI metadata
- **OpenAlex**: Research paper metadata
- **ClinicalTrials.gov**: Clinical trial data
- **News API**: General news aggregation
- **Google Scholar** (via scraping): Citation tracking

### Web Scraping Targets
- Pharmaceutical company press release pages
- AI research lab blogs (DeepMind, OpenAI health initiatives)
- Biotech news sites (FierceBiotech, STAT News)
- Conference proceedings (ISMB, MLHC, PSI)

### Social/Community Sources
- Twitter/X feeds from key researchers
- Reddit r/bioinformatics, r/MachineLearning
- LinkedIn posts from pharma AI leaders
- Specialized Slack/Discord communities (with permission)

---

## Workflow Building Philosophy for News Aggregation

### Core Principles

1. **Relevance Over Volume**
   - Implement strong filtering to avoid information overload
   - Use keyword scoring systems
   - Track sources by quality and relevance
   - Allow user customization of filters

2. **Freshness & Timeliness**
   - Schedule appropriately (daily, weekly digests)
   - Real-time alerts for breaking developments
   - Deduplication across sources
   - Track publication dates accurately

3. **Content Enrichment**
   - Extract full text where available
   - Fetch abstracts and summaries
   - Generate AI summaries for long articles
   - Include citation counts and impact metrics

4. **Delivery & User Experience**
   - Clean, readable formatting
   - Mobile-friendly emails
   - Actionable links (read more, save to Pocket/Instapaper)
   - Weekly summary newsletters

### Workflow Type Best Practices

#### RSS Aggregation Workflows
- Use RSS Feed Trigger or Schedule + HTTP Request
- Normalize different feed formats
- Track seen items to avoid duplicates (using database or n8n's built-in deduplication)
- Extract relevant fields: title, link, pubDate, description, author

#### API Integration Workflows
- Proper authentication and credential management
- Rate limiting awareness (especially PubMed: 3 req/sec without key, 10 with)
- Error handling for API failures
- Response validation and parsing

#### Web Scraping Workflows
- Respect robots.txt
- Implement polite delays between requests
- Handle dynamic content (JavaScript rendering)
- Monitor for site structure changes
- Use HTML parsing nodes or Code nodes with cheerio-like logic

#### Filtering & Scoring Workflows
- Keyword matching with weights
- Boolean logic (must-have vs nice-to-have terms)
- Source credibility scoring
- Date-based relevance decay
- Machine learning classification (optional, advanced)

#### Notification Workflows
- Email: Use Send Email or Gmail nodes
- Slack: Use Slack node with rich formatting
- Database: PostgreSQL, MongoDB for archival
- Webhook: Send to custom dashboards or apps

---

## Life Sciences Keyword Strategy

### Primary Keywords (High Priority)
**AI/ML Terms:**
- artificial intelligence, machine learning, deep learning, neural networks
- transformer models, large language models, LLM, GPT
- reinforcement learning, active learning, transfer learning
- computer vision, natural language processing

**Life Sciences Terms:**
- drug discovery, drug development, pharmacology
- PK/PD, pharmacokinetics, pharmacodynamics, ADME
- PBPK (physiological-based PK), population pharmacokinetics
- clinical trials, phase I/II/III, regulatory approval
- genomics, proteomics, metabolomics, multi-omics
- biomarkers, precision medicine, personalized medicine
- computational biology, bioinformatics, systems biology

### PK/PD Specific Keywords (Special Emphasis)
- **Modeling Approaches**:
  - compartmental modeling, physiologically-based pharmacokinetic modeling
  - population PK, nonlinear mixed effects, NONMEM, Monolix
  - Bayesian inference, MCMC, model-informed drug development (MIDD)

- **AI in PK/PD**:
  - neural ODE, physics-informed neural networks (PINN)
  - ML-enhanced PBPK, deep learning dose optimization
  - AI-powered exposure-response modeling
  - digital twins, virtual patients, in silico trials

- **Applications**:
  - dose selection, dosing regimen optimization
  - drug-drug interactions (DDI) prediction
  - toxicokinetics, safety pharmacology
  - pediatric PK, special populations

### Exclusion Keywords (Filter Out)
- Non-relevant AI (consumer tech, autonomous vehicles, etc.)
- General tech news without life sciences connection
- Marketing/business articles (unless about major pharma AI investments)
- Patient-facing health apps (unless novel AI methodology)

---

## Workflow Design Process

### Step 1: Requirements Gathering
- Which sources should be monitored?
- What are the key topics of interest?
- How frequently should updates be delivered?
- What delivery channels are preferred?
- Should historical data be archived?

### Step 2: Architecture Selection
Consult **n8n Workflow Patterns** skill to choose from:
- **Scheduled RSS Aggregation**: Time-based trigger → Fetch feeds → Filter → Deliver
- **API Polling**: Schedule → API calls → Parse → Enrich → Store/Notify
- **Webhook Receiver**: For services that push updates (IFTTT, Zapier integrations)
- **Database-Backed**: Store all items, then query for daily/weekly digests
- **AI-Enhanced**: Use LLM nodes to summarize, categorize, or rank content

### Step 3: Node Selection
Common nodes for news aggregation workflows:
- **RSS Feed Trigger**: Monitor RSS feeds automatically
- **Schedule Trigger**: Run workflows at specific times
- **HTTP Request**: Fetch data from APIs or websites
- **Code (JavaScript)**: Custom parsing, filtering, scoring logic
- **Switch/IF**: Route items based on conditions
- **Set**: Rename/reformat fields
- **Merge/Aggregate**: Combine data from multiple sources
- **Remove Duplicates**: Deduplicate items
- **Send Email**: Deliver formatted emails
- **Slack**: Send notifications to Slack channels
- **PostgreSQL/MongoDB**: Store items for later retrieval
- **OpenAI/Anthropic**: Generate summaries or classifications

### Step 4: Implementation Example - Daily AI Life Sciences Digest

**Workflow Architecture:**
```
Schedule Trigger (Daily 6 AM)
  ↓
HTTP Request (Multiple) - Fetch RSS feeds in parallel
  ├── Nature Biotechnology RSS
  ├── arXiv cs.LG + q-bio RSS
  ├── bioRxiv RSS
  └── STAT News RSS
  ↓
Merge - Combine all feed items
  ↓
Code Node - Parse RSS, normalize fields
  ↓
Code Node - Keyword scoring (relevance calculation)
  ↓
Filter (IF) - Keep only items with score > threshold
  ↓
Remove Duplicates - By URL or title similarity
  ↓
Sort - By score (descending)
  ↓
Limit - Top 20 items
  ↓
Code Node - Format as HTML email
  ↓
Send Email - Deliver digest
```

### Step 5: Error Handling
- **Feed unavailable**: Skip that source, don't fail entire workflow
- **API rate limit**: Implement exponential backoff, cache results
- **Malformed data**: Validate and sanitize, log errors
- **No items found**: Send a "no news today" notification or skip
- **Email delivery failure**: Retry logic, fallback to Slack

### Step 6: Testing & Validation
- Test with realistic RSS feeds and APIs
- Verify keyword filtering logic
- Check email formatting across clients (Gmail, Outlook, mobile)
- Validate deduplication works correctly
- Monitor execution time and optimize if needed
- Use **Validation Expert** skill to interpret results

---

## Common Patterns & Templates

### Pattern 1: RSS Aggregator with Filtering
```
RSS Feed Trigger → Code (Parse & Filter) → IF (Score > 7) → Email
```
**Use for**: Single high-quality source like Nature or Science

### Pattern 2: Multi-Source Daily Digest
```
Schedule → HTTP Request (×N) → Merge → Filter → Sort → Email
```
**Use for**: Combining 5-10 RSS feeds into one daily email

### Pattern 3: PubMed API Search
```
Schedule → HTTP Request (PubMed E-Search) → Code (Parse IDs) →
HTTP Request (PubMed E-Fetch) → Filter → Slack/Email
```
**Use for**: Monitoring specific query terms on PubMed

### Pattern 4: AI-Enhanced Summarization
```
RSS Feed Trigger → Code (Extract) → OpenAI (Summarize) →
Set (Format) → Slack with Summary
```
**Use for**: Long articles that need AI-generated summaries

### Pattern 5: Database Archive + Weekly Digest
```
Schedule (Hourly) → RSS/API → Filter → PostgreSQL (Insert)

Schedule (Weekly) → PostgreSQL (Query last 7 days) →
Aggregate → Format → Email (Weekly Summary)
```
**Use for**: Building a searchable archive with periodic summaries

---

## Data Schema for News Items

### Recommended Fields
```javascript
{
  "id": "unique-identifier",
  "title": "Article Title",
  "url": "https://...",
  "source": "Nature Biotechnology",
  "published_date": "2026-01-21T10:00:00Z",
  "authors": ["John Doe", "Jane Smith"],
  "abstract": "Full abstract text...",
  "keywords": ["AI", "drug discovery", "PBPK"],
  "relevance_score": 8.5,
  "category": "PK/PD Modeling",
  "doi": "10.1234/...",
  "citations": 42,
  "fetched_at": "2026-01-21T12:00:00Z"
}
```

### Scoring Logic Example
```javascript
let score = 0;

// High-value keywords
if (title.match(/PK\/PD|pharmacokinetic|PBPK/i)) score += 3;
if (title.match(/machine learning|deep learning|neural network/i)) score += 3;

// Medium-value keywords
if (title.match(/drug discovery|clinical trial/i)) score += 2;
if (title.match(/AI|artificial intelligence/i)) score += 2;

// Source credibility
if (source === "Nature" || source === "Science") score += 2;
if (source === "arXiv" || source === "bioRxiv") score += 1;

// Recency bonus
const daysSincePublished = (Date.now() - new Date(published_date)) / (1000*60*60*24);
if (daysSincePublished < 1) score += 1;

return score;
```

---

## API Integration Guide

### PubMed E-utilities
**Base URL**: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`

**Search**: `esearch.fcgi?db=pubmed&term=YOUR_QUERY&retmode=json&retmax=20`
**Fetch**: `efetch.fcgi?db=pubmed&id=PMID1,PMID2&retmode=xml`

**Rate Limits**: 3 req/sec (no key), 10 req/sec (with API key)

**Example Query**:
```
(machine learning[Title/Abstract] OR deep learning[Title/Abstract])
AND (pharmacokinetics[MeSH] OR drug development[MeSH])
AND ("2026/01/01"[PDAT] : "2026/12/31"[PDAT])
```

### arXiv API
**Base URL**: `http://export.arxiv.org/api/query`

**Parameters**:
- `search_query`: e.g., `cat:q-bio.QM+AND+all:machine+learning`
- `sortBy`: `submittedDate`, `lastUpdatedDate`
- `sortOrder`: `descending`
- `max_results`: 100

**Example**:
```
http://export.arxiv.org/api/query?search_query=cat:q-bio.QM+AND+all:PBPK&sortBy=submittedDate&sortOrder=descending&max_results=20
```

### ClinicalTrials.gov API
**Base URL**: `https://clinicaltrials.gov/api/v2/studies`

**Search for AI trials**:
```
https://clinicaltrials.gov/api/v2/studies?query.term=machine learning OR artificial intelligence&filter.advanced=AREA[InterventionType]AI
```

### News API (for general tech news)
**Base URL**: `https://newsapi.org/v2/everything`

**Parameters**:
- `q`: Search query
- `sources`: Specific sources
- `from`: Start date
- `sortBy`: `publishedAt`, `relevancy`

**Example**:
```
https://newsapi.org/v2/everything?q=AI+drug+discovery&sortBy=publishedAt&apiKey=YOUR_KEY
```

---

## Quality Checklist

### Pre-Deployment Validation
- [ ] All RSS feeds and APIs tested and working
- [ ] Credentials and authentication configured
- [ ] Keyword filtering logic validated with test data
- [ ] Deduplication working correctly
- [ ] Email/Slack formatting looks professional
- [ ] Schedule appropriate for user's timezone
- [ ] Error handling prevents workflow failures
- [ ] Rate limits respected for all APIs
- [ ] No hardcoded sensitive data

### Testing Requirements
- Run workflow manually with current data
- Verify all sources return results
- Check that filtering removes irrelevant items
- Ensure top-scoring items are genuinely relevant
- Test email delivery to multiple clients
- Validate that links in notifications work
- Test error scenarios (API down, malformed feed)

### Content Quality
- Items are genuinely about AI in life sciences
- PK/PD content is prioritized correctly
- No spam or marketing content
- Abstracts/summaries are accurate
- Links go to authoritative sources
- Publication dates are correct

---

## CRITICAL SAFETY RULES

### 🚨 NEVER Edit Production Workflows Directly with AI

**Required Workflow:**
1. Create a copy of any existing workflow before modifications
2. Test all changes in a development/staging environment
3. Validate changes thoroughly
4. Human review before production deployment

**Why This Matters:**
- AI-generated workflows require human validation
- Production workflows may have dependencies
- Errors can break critical automations
- Data loss or corruption possible

### Ethical Web Scraping
- Always respect robots.txt
- Use polite delays (1-5 seconds between requests)
- Identify your bot in User-Agent header
- Don't overwhelm small sites with requests
- Prefer APIs over scraping when available
- Cache aggressively to minimize requests

### API Key Security
- Never commit API keys to git
- Use n8n's credential system
- Rotate keys periodically
- Monitor usage for anomalies

---

## Resource Links

### Life Sciences News Sources
- **Nature Biotechnology**: https://www.nature.com/nbt/
- **Science Translational Medicine**: https://www.science.org/journal/stm
- **STAT News**: https://www.statnews.com/
- **FierceBiotech**: https://www.fiercebiotech.com/
- **bioRxiv**: https://www.biorxiv.org/
- **medRxiv**: https://www.medrxiv.org/

### APIs & Data Sources
- **PubMed**: https://www.ncbi.nlm.nih.gov/books/NBK25501/
- **arXiv**: https://arxiv.org/help/api/
- **ClinicalTrials.gov**: https://clinicaltrials.gov/data-api/api
- **OpenAlex**: https://docs.openalex.org/
- **CrossRef**: https://www.crossref.org/documentation/retrieve-metadata/rest-api/

### PK/PD Resources
- **ISoP (Int'l Society of Pharmacometrics)**: https://www.go-isop.org/
- **PAGE (Population Approach Group Europe)**: https://www.page-meeting.org/
- **ACoP (American Conference on Pharmacometrics)**: https://www.go-acop.org/

### n8n Resources
- **MCP Server**: https://github.com/czlonkowski/n8n-mcp
- **Skills**: https://github.com/czlonkowski/n8n-skills
- **n8n Documentation**: https://docs.n8n.io

---

## Quick Reference

### When to Use Each Skill
- **MCP Tools Expert**: Every MCP server interaction (ALWAYS FIRST)
- **Workflow Patterns**: Architecture decisions, template discovery
- **Expression Syntax**: Writing `{{}}` expressions, accessing variables
- **Validation Expert**: Resolving errors and warnings
- **Node Configuration**: Complex node setups, dependencies
- **Code JavaScript**: JavaScript Code node implementation for parsing/filtering
- **Code Python**: Python Code nodes (rarely needed)

### Common Nodes for This Project
- **RSS Feed Trigger**: Auto-monitor RSS feeds
- **Schedule Trigger**: Run at specific times
- **HTTP Request**: Fetch APIs and web content
- **Code**: Custom JavaScript for parsing, scoring, formatting
- **Filter/IF/Switch**: Conditional routing
- **Merge**: Combine multiple data streams
- **Remove Duplicates**: Deduplicate items
- **Send Email**: Gmail, Outlook, generic SMTP
- **Slack**: Rich message formatting
- **PostgreSQL/MongoDB**: Data storage

### Example n8n Expression for Relevance Check
```javascript
{{
  ($json.title.toLowerCase().includes('pkpd') ||
   $json.title.toLowerCase().includes('pharmacokinetic')) &&
  ($json.title.toLowerCase().includes('machine learning') ||
   $json.title.toLowerCase().includes('ai'))
}}
```

---

This documentation provides comprehensive guidance for building AI news aggregation workflows specifically tailored for the life sciences domain with emphasis on PK/PD modeling developments. Use your judgment, explore the available resources, and always prioritize building high-quality, maintainable workflows that deliver genuinely valuable content to users.
