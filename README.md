# FT1 Pi Finance Agent

Use Pi to research a public company, check the evidence behind a memo and see how the analysis changes when you change the investor profile. The first example uses Cloudflare (NET).

[Step-by-step exercise](WORKSHOP.md) · [FT1 slides](https://github.com/cyne-wulf/FT1-Slides) · [Workshop guide](https://github.com/cyne-wulf/Build-Your-Own-Financial-Agent-Workshop)

Start with [Pi](https://pi.dev/) and a configured model. The exercise uses public sources and needs no paid financial data subscription or private documents. Your model provider may require a login or charge for usage.

## Quick Start

```bash
git clone https://github.com/cyne-wulf/FT1-Pi-Finance-Agent
cd FT1-Pi-Finance-Agent
pi
```

In Pi, enter the following prompt.

```text
Use the due-diligence skill to run examples/demo-cloudflare-dd.md.
```

## What The Demo Does

- Uses Cloudflare (`NET`) as the default target.
- Loads the investor profile from `.pi/demo-profile.md`.
- Uses `pi-ask-user` for optional preference capture and input-data prompts.
- Searches public Internet sources and public filings.
- Uses lazy finance MCP servers through `pi-mcp-adapter`.
- Produces `outputs/cloudflare-dd-demo/index.html` plus local CSS/JS assets.
- Links the memo to reported figures, charts, risks, open questions and a source log.
- Renders at least one simple chart when public financial or market data is available.

## Data sources

Start with filings and company financial releases. Public product documentation describes what a company offers. Check adoption and revenue claims against reported results. Date market data and flag any missing sources.

## Pi Packages

`.pi/settings.json` loads:

- `npm:pi-web-access` for web search, URL fetch, public PDFs, GitHub repos, and cited source gathering.
- `npm:pi-ask-user` for lightweight preference capture and input-data prompts.
- `npm:pi-mcp-adapter` for lazy finance MCP access.
- `npm:pi-memctx` for the demo investor profile and later preference memory.
- `npm:@walterra/pi-charts` for simple Vega-Lite charts.
- `npm:pi-multiagent` for optional parallel diligence lanes.

You can accept the default profile or answer the optional questions to change the emphasis of the research.

## MCP Servers

`.mcp.json` configures lazy, no-key public finance servers:

- `publicfinance`: SEC filings, XBRL facts, Treasury rates, BLS data, and macro snapshots.
- `sec-edgar`: filing discovery, 10-K/10-Q section extraction, company facts, insider transactions, and filing search.

Optional: some SEC clients recommend setting a descriptive `SEC_EDGAR_USER_AGENT`, such as:

```bash
export SEC_EDGAR_USER_AGENT="Your Name your.email@example.com"
```

The baseline demo is designed to run without requiring attendees to set this.

## Customize After The Demo

Try changing:

- `.pi/demo-profile.md` for a different investor style.
- `examples/demo-public-company-dd.md` for another public-company target.
- `.agents/skills/due-diligence/SKILL.md` to change the diligence workflow.
- `.pi/agents/` to add or modify diligence lanes.
- `templates/demo-page.html` and `templates/demo-assets/` to change the visual artifact.
- `templates/investment-memo.md` to change the embedded memo shape.
- `.agents/skills/due-diligence/references/source-quality.md` to tighten source rules.

## Try another run

```text
Use the due-diligence skill to run examples/demo-cloudflare-dd.md.
```

```text
Run the same self-contained diligence workflow for Datadog (`DDOG`). Do not require uploads, API keys, account signup, private data rooms, or local files.
```

```text
Customize the demo profile for early-stage AI infrastructure investing, then rerun the Cloudflare visual diligence artifact.
```

## Check your work

Open `outputs/cloudflare-dd-demo/index.html`. Pick one number in the memo and trace it through the chart to a filing. Check its units and period. Then pick one conclusion and ask what new evidence would change it. Keep the output local until you have reviewed its contents.
