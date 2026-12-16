# Cashless Watch

AI-powered fintech intelligence for India — daily briefs, themed deep dives, research, explainers and fintech stock summaries from CashlessConsumer.

**Live:** https://watch.cashlessconsumer.in  
**Repo:** https://github.com/CCAgentOrg/cashless-watch

## Scheduled agents

Content is generated and published by automated agents. The machine-readable registry is `agents.json`; the agent instructions live in `content/agents/`.

| Agent | Schedule | Focus | Output |
|---|---|---|---|
| Daily Fintech Brief | Daily, 8:00 AM IST | Top fintech stories from the last 24 hours with stock cross-reference | `content/posts/YYYY-MM-DD-fintech-brief.md` |
| Stock Market Summary | Market days (Mon–Fri), 8:15 AM IST | Pre-market summary of indices, banks and pure-play fintech | `content/posts/` |
| Themed Deep Dive | Daily, 8:30 AM IST | Rotating sector analysis (Mon–Fri) | `content/posts/YYYY-MM-DD-fintech-deep-dive-*.md` |
| Weekly Deep Research | Sundays, 9:00 AM IST | Long-form analysis of the week's developments | `content/posts/` |
| Weekly Satire | Saturdays, 10:00 AM IST | Satire on consumer-rights risks in digital finance | `content/posts/` |
| 101 Explainer Agent | Wednesdays, 9:00 AM IST | Encyclopedic fintech/regulatory guides | `content/explainers/101-*.md` |
| Weekly Self-Improvement Audit | Thursdays, 12:00 PM IST | Agent capability audit and improvement proposals | review/notes |

## Repository layout

```
content/
  agents/       agent instruction files
  posts/        daily briefs, deep dives, stock summaries, research and satire
  explainers/   101 explainer series
  about.md      site about page
agents.json     agent registry (names, schedules, prompts)
archetypes/     Hugo content archetypes
layouts/        Hugo templates (includes the broadsheet homepage override)
assets/         CSS and site assets
static/         static files
scripts/        maintenance and generation helpers
hugo.toml       Hugo configuration
```

The site is built with **Hugo** using the **PaperMod** theme, with a custom broadsheet homepage (`layouts/index.html` + `assets/css/broadsheet.css`). Inner pages use PaperMod.

## Local development

```sh
hugo server --buildDrafts --disableFastRender
hugo --minify
```

Deployment is via GitHub Actions on push to `main` (Hugo build → GitHub Pages). Content front matter must be strict YAML.

## Related sites

- **DPI Watch** — https://dpiwatch.cashlessconsumer.in — India's DPI stock and policy coverage
- **CashlessConsumer** — https://cashlessconsumer.in
- **CCAgentOrg** — https://github.com/CCAgentOrg

## Contributing and license

Agent instructions are open source: open an issue or PR against `content/agents/` to improve them. Manual posts can be added under `content/posts/`.

Content is published under **CC BY-SA 4.0** — see `LICENSE`.
