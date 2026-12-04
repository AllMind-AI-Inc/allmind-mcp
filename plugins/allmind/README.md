# AllMind

Use AllMind in Claude to research public companies, compare earnings across reporting periods, and read the filings behind a figure. Ask for a company's revenue, the period it covers, its currency and units, and a link to the source. The plugin includes four skills for company research, earnings analysis, thesis review, and work with saved AllMind material.

## Connect your account

Select **Connect** and sign in to AllMind in your browser. Claude connects to `https://mcp.useallmind.ai/mcp` over HTTPS using OAuth. Your AllMind organization determines which datasets and tools you can use. The production connection requests market research access. If your connection has market access only, paste the thesis you want to review.

Claude Code supports direct installation from AllMind's marketplace.

```text
/plugin install allmind --marketplace AllMind-AI-Inc/allmind-mcp
```

When you use an AllMind tool, Claude sends your research inputs, such as a ticker, fiscal period, or search phrase, to AllMind. AllMind returns the permitted results and source links to Claude. If your account includes financial workbook downloads, requesting one creates a temporary link and may use your download allowance. [Connection guide](https://allmind.ai/auth.md) · [Support](https://allmind.ai/contact) · [Privacy](https://allmind.ai/privacy) · [Terms](https://allmind.ai/terms)
