# aistudio-skills

English | [中文](./README.zh.md)

Skills shared by AIStudio for improving daily work efficiency with Claude Code.

## Prerequisites

- Node.js environment installed
- Ability to run `npx` commands

## Installation

### Quick Install (Recommended)

```bash
npx skills add <your-github-username>/aistudio-skills
```

### Register as Plugin Marketplace

Run the following command in Claude Code:

```bash
/plugin marketplace add <your-github-username>/aistudio-skills
```

### Install Skills

**Option 1: Via Browse UI**

1. Select **Browse and install plugins**
2. Select **aistudio-skills**
3. Select the plugin(s) you want to install
4. Select **Install now**

**Option 2: Direct Install**

```bash
# Install SEO skills plugin
/plugin install seo-skills@aistudio-skills
```

**Option 3: Ask the Agent**

Simply tell Claude Code:

> Please install Skills from github.com/<your-github-username>/aistudio-skills

## Available Plugins

| Plugin | Description | Skills |
|--------|-------------|--------|
| **seo-skills** | SEO optimization and marketing | [seo-specialist](#aistudio-seo-specialist) |

## Update Skills

To update skills to the latest version:

1. Run `/plugin` in Claude Code
2. Switch to **Marketplaces** tab
3. Select **aistudio-skills**
4. Choose **Update marketplace**

You can also **Enable auto-update** to get the latest versions automatically.

## Available Skills

### SEO Skills

SEO optimization and marketing skills.

#### aistudio-seo-specialist

Expert SEO strategist specializing in technical SEO, content optimization, and search engine rankings.

```bash
# Full SEO audit
/aistudio-seo-specialist audit https://example.com

# Keyword research
/aistudio-seo-specialist keywords "topic or niche"

# Content optimization
/aistudio-seo-specialist optimize path/to/content.md

# Technical SEO check
/aistudio-seo-specialist technical https://example.com

# Competitor analysis
/aistudio-seo-specialist competitor https://competitor.com
```

**Capabilities**:

| Area | Description |
|------|-------------|
| Technical SEO | Crawlability, indexability, site speed, mobile optimization |
| On-Page SEO | Title tags, meta descriptions, headers, content optimization |
| Off-Page SEO | Backlink analysis, domain authority, link building |
| Keyword Research | Search volume, difficulty, intent classification |
| Competitor Analysis | Ranking comparison, content gaps, opportunities |
| Schema Markup | Structured data implementation and validation |

**Analysis Tools**:
- Google Search Console integration
- Google Analytics insights
- PageSpeed Insights metrics
- Rich Results Test validation
- Screaming Frog style analysis
- SEMrush/Ahrefs style research

**Deliverables**:
- Technical SEO audit report
- Keyword research documentation
- Content optimization guide
- Schema implementation templates
- Monthly performance reports

## Customization

All skills support customization via `EXTEND.md` files.

**Extension paths** (checked in priority order):
1. `.aistudio-skills/<skill-name>/EXTEND.md` - Project-level
2. `~/.aistudio-skills/<skill-name>/EXTEND.md` - User-level

## License

MIT
