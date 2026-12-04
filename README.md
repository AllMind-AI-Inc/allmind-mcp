# AllMind

Use AllMind to research public companies, compare earnings across reporting periods, and read the filings behind a figure. Sign in with an AllMind account that has research access. The connection uses your organization's data entitlements.

> Use AllMind to find Microsoft's FY2024 total revenue. Show the fiscal period, currency and units, and link the source.
>
> Read a risk-factor passage in Apple's FY2024 Form 10-K and explain how it bears on a claim about the business.

## Connect

The hosted Streamable HTTP endpoint is `https://mcp.useallmind.ai/mcp`. Select OAuth and complete the AllMind sign-in and consent flow in your browser. If your client asks how to register, choose automatic registration. Your workspace administrator may need to enable custom integrations.

| Client | How to add AllMind |
| --- | --- |
| ChatGPT | In **Plugins**, select **+ → Add custom MCP server**. Enter the endpoint, select OAuth and choose **Create as a plugin**. Enable AllMind in a new chat. [ChatGPT setup](https://developers.openai.com/plugins/build/plugins#create-and-test-a-plugin-locally-with-an-mcp-server) |
| Claude | In **Customize → Connectors**, add a custom connector named **AllMind** using the endpoint, then select **Connect**. To include the four skills, upload the Claude plugin ZIP under **Customize → Plugins** where custom uploads are available. [Download the Claude ZIP](https://github.com/AllMind-AI-Inc/allmind-mcp/releases/download/v0.2.0/allmind-claude-0.2.0.zip) · [Claude connector setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| Claude Code | Run the two commands below, then open `/mcp` to authorize AllMind. |
| Codex CLI | Add the GitHub marketplace and install the plugin with the commands below. |
| Grok Bot | Open the setup prompt in your signed-in primary Bot, review it and send it. On the Connect card, select **Authenticate** or **Authorize** and sign in to AllMind. On desktop you can also use **Connect apps → Add a custom connector → Remote HTTPS**, enter the endpoint and select **Add plugin**. [Open setup prompt in Grok Bot](https://cursor.com/grok-bot/link/v1/prompt?text=Add%20AllMind%20as%20a%20remote%20HTTPS%20MCP%20connector%20at%20https%3A%2F%2Fmcp.useallmind.ai%2Fmcp%20and%20let%20me%20sign%20in%20with%20OAuth.) · [Grok Bot setup](https://docs.grok.com/grok-bot/computer-and-apps) |
| Grok team | On a team with custom connectors enabled, an admin can choose **Add Connector → Other** and enter the endpoint. Team members then connect their AllMind accounts in **Connectors**. [Grok team setup](https://docs.grok.com/grok/connector-management) |
| Gemini CLI | Install the extension from GitHub with the command below. Start Gemini and use `/mcp auth allmind` if prompted. |

**Claude Code**

The marketplace installs the same folder used for the Claude directory submission. [Claude plugin files](https://github.com/AllMind-AI-Inc/allmind-mcp/tree/main/plugins/allmind)

```shell
claude plugin marketplace add AllMind-AI-Inc/allmind-mcp
claude plugin install allmind@allmind-research
```

**Codex CLI**

```shell
codex plugin marketplace add AllMind-AI-Inc/allmind-mcp
codex plugin add allmind@allmind-research
```

**Gemini CLI**

```shell
gemini extensions install https://github.com/AllMind-AI-Inc/allmind-mcp
```

## Research and permissions

The plugin includes four skills covering company research, earnings, thesis review and work with saved AllMind material. Adding the endpoint by itself gives your client the server's tools. Installing the bundle also provides the skill instructions. The production connection requests market research access. The workspace skill can read saved material only when the connection exposes those tools. With market-only access, paste the thesis you want to review.

When a tool runs, your client sends its arguments, such as a ticker, date range or search phrase, to AllMind over HTTPS. AllMind returns the research results and available source links to that client. A link may open the original document or a dated excerpt. If your account includes financial workbook downloads, requesting one creates a temporary download link and may use your download allowance. Source and download links can expire. The distributed package contains client configuration and Markdown instructions. It uses a hosted server and runs no local install scripts.

For connection help, check the account and organization selected during consent. To switch organizations, disconnect AllMind in your client and reconnect. [Connection guide](https://allmind.ai/auth.md) · [Support](https://allmind.ai/contact) · [Privacy](https://allmind.ai/privacy) · [Terms](https://allmind.ai/terms)
