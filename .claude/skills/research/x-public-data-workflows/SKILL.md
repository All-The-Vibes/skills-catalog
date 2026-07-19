---
name: x-public-data-workflows
description: >-
  Public X data research with Xquik REST API or MCP. Use for scoped search,
  monitoring, extraction, normalization, and evidence-backed analysis workflows.
---

# X Public Data Workflows Skill

## Core Principle

Collect only authorized public X data, keep workflows reproducible, and verify
outputs before analysis.

Good X data workflows:

- Start with a clear research question
- Use scoped queries, handles, keywords, or URLs
- Respect account permissions and platform rules
- Store raw results separately from analysis notes
- Record parameters so the run can be repeated
- Avoid private, sensitive, or unsupported data collection

---

## When to Use This Skill

Use this skill when you need to:

- Search public posts for a keyword, URL, cashtag, or hashtag
- Collect public profile or follower context for an analysis task
- Monitor public keywords and route events into downstream workflows
- Normalize X data before reporting, enrichment, or review
- Connect an agent to Xquik through MCP for repeatable data tasks

Do not use this skill for:

- Private account data without authorization
- Credential collection, account takeover, or evasion workflows
- Claims that require data outside the returned evidence
- Bulk collection without a defined purpose and retention plan

---

## Setup

### REST API

1. Create an Xquik API key in the Xquik dashboard.
2. Read the public API docs: `https://docs.xquik.com`.
3. Store the key in a local secret store or environment variable.
4. Test one low-volume request before running a larger workflow.

### MCP

1. Read the MCP overview: `https://docs.xquik.com/mcp/overview`.
2. Use the public manifest: `https://xquik.com/.well-known/mcp.json`.
3. Connect the client to `https://xquik.com/mcp`.
4. Authenticate with OAuth 2.1 or an API key from your secret store.
5. Ask the agent to explore available Xquik tools before calling them.

---

## Workflow

### 1. Define the Question

Write the question in one sentence:

```text
Which public posts mention [topic] during [time window], and what evidence
supports the summary?
```

Include:

- Search terms or public URLs
- Time window
- Required fields
- Expected output format
- Retention plan for raw data

### 2. Choose the Access Path

Use REST API when:

- You need scripted jobs, scheduled runs, or batch processing
- You want explicit request and response handling
- You are integrating with existing backend code

Use MCP when:

- An agent should choose the right Xquik endpoint
- You need exploratory data collection
- You want tool calls recorded in the agent workflow

### 3. Run a Small Probe

Start with a small request:

- Limit results
- Log the query parameters
- Verify response fields
- Check rate, pagination, and missing-data behavior
- Confirm the output answers the research question

### 4. Normalize Results

For each returned item, preserve:

- Source URL or stable identifier
- Author or entity handle when public
- Timestamp
- Text or structured fields needed for the task
- Collection parameters
- Any known filters or exclusions

Keep summaries separate from raw records.

### 5. Validate the Analysis

Before using the result:

- Spot-check representative source URLs
- Compare counts against the requested limit and filters
- Separate facts from interpretation
- Mark gaps where data is absent or incomplete
- Avoid claims that the collected data does not support

---

## Agent Prompt Template

```text
Use the x-public-data-workflows skill.

Question:
[Write the research question.]

Data boundary:
- Public X data only
- No private account data
- No credential handling in chat

Inputs:
- Terms or URLs:
- Time window:
- Max results:
- Required fields:

Output:
- Raw result summary
- Evidence-backed findings
- Gaps and caveats
- Reproducible parameters
```

---

## REST Workflow Template

```text
Task:
Build a small script that calls the Xquik REST API for [endpoint or task].

Requirements:
- Read the API key from a secret store or environment variable
- Do not print the API key
- Keep query parameters in a config object
- Save raw JSON separately from the report
- Include pagination only when required
- Handle empty results with a clear diagnostic message
```

---

## MCP Workflow Template

```text
Task:
Use the Xquik MCP server to collect public X data for [question].

Steps:
1. Explore available Xquik tools.
2. Pick the narrowest tool for the input.
3. Run one small request first.
4. Summarize only evidence returned by the tool.
5. List parameters and gaps.
```

---

## Safety Checklist

Before running:

- [ ] Purpose is documented
- [ ] Inputs are public handles, keywords, URLs, or IDs
- [ ] API key is stored outside chat and source control
- [ ] Request volume is scoped to the task
- [ ] Retention plan is clear
- [ ] Output does not expose secrets or private data

Before publishing:

- [ ] Source evidence is cited or retained
- [ ] Unsupported claims are removed
- [ ] Private data is excluded
- [ ] Method and parameters are reproducible
- [ ] Limitations are documented

---

## Integration with Other Skills

- Use `technical-research` to frame the research question.
- Use `evaluation` to compare signals across tools or sources.
- Use `technical-writing` to turn findings into a readable report.
- Use `git-hygiene` when committing scripts or reports.

---

## Quick Reference

1. Define the question.
2. Choose REST API or MCP.
3. Run a small probe.
4. Normalize raw data.
5. Validate evidence.
6. Report findings with gaps.

Remember: good public data workflows are scoped, reproducible, and evidence-led.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
