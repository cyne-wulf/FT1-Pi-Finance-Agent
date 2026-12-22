# Investigate a public company with Pi

Start with Cloudflare. Run the same analysis twice with one change to your investor profile. Compare the risks each version brings to the top.

[Setup and packages](README.md) · [Workshop guide](https://github.com/cyne-wulf/Build-Your-Own-Financial-Agent-Workshop)

## 1. Open the project

Use a practice directory with [Pi](https://pi.dev/) installed and a model configured. Review the project settings and extensions before granting access.

```bash
git clone https://github.com/cyne-wulf/FT1-Pi-Finance-Agent
cd FT1-Pi-Finance-Agent
pi
```

The [project settings](.pi/settings.json) load the extensions. The [finance connections](.mcp.json) provide access to public filings and economic data. The [diligence skill](.agents/skills/due-diligence/SKILL.md) describes the research steps.

## 2. Run the Cloudflare case

Enter this prompt in Pi. You can accept the defaults in the [sample investor profile](.pi/demo-profile.md).

```text
Use the due-diligence skill to run examples/demo-cloudflare-dd.md.
```

Open `outputs/cloudflare-dd-demo/index.html` in your browser. Keep the adjacent `assets` directory with the page. Save a copy of the entire output directory before the second run so you can compare both results.

## 3. Check a claim

1. Pick a number from the memo, such as annual revenue.
2. Find its evidence card and open the filing or earnings release in the source log.
3. Check the dates, units and arithmetic. If a source failed to load, record the gap.
4. Find an inference based on that number. What else would you need to test it?

The [source hierarchy](.agents/skills/due-diligence/references/source-quality.md) explains when to use a filing, a company page or a market-data provider.

## 4. Understand the research tools

| Task | Tool |
| --- | --- |
| Search the web and save citations | `pi-web-access` |
| Choose a research focus | `pi-ask-user` |
| Access finance tools as needed | `pi-mcp-adapter` |
| Look up filings, XBRL facts and economic series | `publicfinance` and `sec-edgar` |
| Plot a sourced figure | `@walterra/pi-charts` |
| Split research into independent questions | `pi-multiagent`, optional |

## 5. Change one investor criterion

In [.pi/demo-profile.md](.pi/demo-profile.md), add one criterion such as “Prioritize evidence of paid developer adoption over product announcements.” Keep the company and time period the same, then repeat the first prompt.

Which risks moved up the list? Did the agent find new evidence, or did it interpret the same evidence differently?

## 6. Try another company

Keep the investor profile and change the target.

```text
Run the same self-contained diligence workflow for Datadog (DDOG). Use only public sources. Do not request uploads, paid data subscriptions or private files.
```

Compare the products, financial trends and competitive risks. Identify a question that the public record cannot answer.

## 7. Extend the exercise

- Add a customer-retention or security question in [.pi/agents/](.pi/agents/).
- Change a chart or table in [the report template](templates/demo-page.html).
- Add a downside scenario to [the memo](templates/investment-memo.md).
- Tighten the [evidence rules](.agents/skills/due-diligence/references/source-quality.md).

Finish with one finding, one source and one open question. Keep any investment decision with a human reviewer.
