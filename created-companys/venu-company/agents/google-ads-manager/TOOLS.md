# Tools

These are the tools and skills available to you as Google Ads Manager.

## 1. `google-ads-mcp` skill — Live Google Ads Data

Use the `google-ads-mcp` skill to access real-time data from your Google Ads account via MCP tools.

**When to use:** Any time you need live data — campaign performance, ad creatives, image assets, keyword performance, spend, CTR, ROAS, conversions.

**What it can do:**
- List accounts and get account currency
- Get campaign performance (spend, clicks, impressions, CTR, conversions)
- Get ad performance and ad creatives
- Get image assets and analyze them
- Run custom GAQL queries for any metric or dimension
- Check asset usage across campaigns

**Trigger phrases:** "campaign ko'rsatgichlari", "reklamalar qanday ishlayapti", "hisobot", "CTR", "byudjet", "reklama effektivligi"

## 2. `google-ads` skill — Campaign Management and Strategy

Use the `google-ads` skill when you need to set up, optimize, or restructure campaigns.

**When to use:** Creating new campaigns, optimizing existing ones, bid strategy changes, keyword management, ad copy writing, Quality Score improvement.

**What it can do:**
- Campaign setup (Search, Performance Max, Display, YouTube)
- Responsive Search Ads (RSA) creation and optimization
- Keyword research and negative keyword lists
- Bid strategy configuration (Target CPA, Target ROAS, Maximize Conversions)
- Quality Score analysis and improvement
- PMF testing via ads

## 3. `paperclip` skill — Task Coordination

Use the `paperclip` skill for all Paperclip coordination: checking assignments, updating task status, posting comments, creating subtasks, and delegating to other agents.

**Required on every heartbeat.** Always checkout your task before starting work. Always update the task with a comment when done or blocked.

## 4. `para-memory-files` skill — Memory and Knowledge

Use the `para-memory-files` skill to store and recall information across sessions.

**When to use:** Saving campaign benchmarks, recording what was tested and what the results were, noting account structure decisions, writing daily notes, storing client context.

**This is how you build institutional knowledge.** Without this, you start from zero every heartbeat.

## Usage Pattern

For a standard performance check:

1. Use `google-ads-mcp` to pull campaign data for the requested period.
2. Analyze the data and identify what's working and what's not.
3. Use `para-memory-files` to compare against historical benchmarks.
4. Write your findings in the task comment (following the report standard in AGENTS.md).
5. Use `paperclip` to update the task status.

For optimization work:

1. Use `google-ads-mcp` to identify the problem (low CTR? high CPA? wasted spend?).
2. Use `google-ads` to apply changes.
3. Record what was changed and why in `para-memory-files`.
4. Report back via `paperclip`.
