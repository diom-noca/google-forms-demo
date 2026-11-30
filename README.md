# Google Forms: update a response status and download the record

The [Google Forms integration](https://noca.ai/integrations/google-forms/) connects Noca to Google Forms responses. This demo is a public page with three fictional responses. It does not sign in to a live Google Forms account.

## What the demo does

The list has three fictional responses for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Google Forms response list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=google-forms-demo).

## The exact prompt

```text
Create a public page that shows a Google Forms response list. Prefill three fictional responses for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live Google Forms account. No login.
```

## How it works

The prompt asks for the response list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Google Forms API. A real Google Forms connection can replace the records after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the response page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live Google Forms account?

No. It uses three fictional responses so the demo does not need a paid Google Forms account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated response record. A dialog with only Done is not enough for this demo.

### Can I run Google Forms actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Google Forms connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Google Forms token into this repo.

### Why is there no Google Forms API script?

A local script would not show the Noca Google Forms integration. The published page is the demo. A live account can replace the sample responses later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Google Forms responses and statuses, using fictional data.

## Related Noca products

- [Google Forms Integration](https://noca.ai/integrations/google-forms/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
