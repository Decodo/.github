<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Decodo/.github/main/assets/decodo-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Decodo/.github/main/assets/decodo-logo-light.svg" alt="Decodo" width="200">
  </picture>
</p>

<h3 align="center">The web data layer for developers and AI agents</h3>

<p align="center">
  Proxies you route your own traffic through, and a managed Web Data API that handles<br>
  rotation, JavaScript rendering, and anti-bot work for you.
</p>

<p align="center">
  <b>115M+</b> residential IPs &nbsp;·&nbsp; <b>195+</b> locations &nbsp;·&nbsp; <b>99.99%</b> success rate
</p>

<p align="center">
  <a href="https://dashboard.decodo.com/"><b>Get started</b></a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/docs/introduction">Documentation</a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/docs/web-data-api-introduction">Web Data API</a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/docs/residential-proxy-quick-start">Proxies</a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/docs/code-integration">Proxy integrations</a> &nbsp;·&nbsp;
  <a href="https://decodo.com/pricing">Pricing</a>
</p>

<p align="center">
  <sub>Free plan: up to 10K requests a month, no credit card required. Formerly Smartproxy, operating since 2018.</sub>
</p>

---

## Two ways in

### Web Data API — one key, four endpoints

Managed. You send a URL, you get data back. Rotation, JavaScript rendering, and anti-bot
handling are built in, and you pay only for successful requests.

| Endpoint | Use it to | You get |
|---|---|---|
| `/scrape` | Read one page, including from sites that block plain requests | HTML or Markdown for any URL; parsed JSON for 100+ targets |
| `/search` | Get live search results as data | Search results as JSON |
| `/map` | Find a site's URLs before you read them | Up to 100,000 URLs as JSON |
| `/crawl` | Pull a whole site section | Markdown or HTML per page, up to 10,000 pages, async |

```bash
curl -X POST 'https://data.decodo.com/v1/scrape' \
  -H 'Authorization: Bearer <API_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://ip.decodo.com", "markdown": true}'
```

### Proxies — route your own traffic

Unmanaged. You keep your scraper, we give you the IPs. All types share one gateway and
support country, state, city, and ASN targeting.

| Type | Reach for it when | Docs |
|---|---|---|
| **Residential** | Strict sites that block datacenter traffic. Rotating or sticky sessions | [Quick start](https://help.decodo.com/docs/residential-proxy-quick-start) |
| **Mobile** | The most aggressive anti-bot systems. 3G/4G/5G carrier IPs | [Quick start](https://help.decodo.com/docs/mobile-proxy-quick-start) |
| **ISP (static residential)** | A stable identity across long sessions | [Pay per GB](https://help.decodo.com/docs/isp-pay-per-gb-proxy-quick-start) · [Dedicated](https://help.decodo.com/docs/dedicated-isp-proxy-quick-start) |
| **Datacenter** | Speed and low cost on unprotected targets | [Pay per GB](https://help.decodo.com/docs/datacenter-pay-per-gb-proxy-quick-start) · [Dedicated](https://help.decodo.com/docs/dedicated-datacenter-proxy-quick-start) |

```bash
curl -U 'USERNAME:PASSWORD' -x gate.decodo.com:7000 https://ip.decodo.com/
```

Want anti-bot handling without building a scraper? [Site Unblocker](https://help.decodo.com/docs/site-unblocker-quick-start)
is a proxy endpoint with unblocking built in.

---

## Pick your entry point

**AI agents and MCP clients** — [`mcp-server`](https://github.com/Decodo/mcp-server)

```json
{
  "mcpServers": {
    "Decodo": {
      "url": "https://mcp.decodo.com/mcp",
      "headers": { "Authorization": "Bearer <API_KEY>" }
    }
  }
}
```

**Terminal and coding agents** — [`cli`](https://github.com/Decodo/cli) · [`agent-skills`](https://github.com/Decodo/agent-skills)

```bash
curl -fsSL https://decodo.github.io/cli/install.sh | sh
decodo setup
decodo scrape https://ip.decodo.com
```

**Your own code** — [`sdk-python`](https://github.com/Decodo/sdk-python) · [`sdk-ts`](https://github.com/Decodo/sdk-ts) · [`sdk-go`](https://github.com/Decodo/sdk-go)

```python
# pip install decodo-sdk   (Python 3.10+)
from decodo import DecodoClient, DecodoConfig, Target, UniversalParams, WebScrapingApiConfig

client = DecodoClient(
    DecodoConfig(web_scraping_api=WebScrapingApiConfig(api_key="<API_KEY>"))
)
result = client.web_scraping_api.scrape(
    UniversalParams(target=Target.Universal, url="https://ip.decodo.com", markdown=True)
)
```

---

## Repositories

**Official clients**

| Repo | What it's for |
|---|---|
| [`mcp-server`](https://github.com/Decodo/mcp-server) | MCP server. Hosted at `mcp.decodo.com/mcp`, or run it locally |
| [`cli`](https://github.com/Decodo/cli) | Scrape, search, map, and crawl from a shell, a script, or CI |
| [`agent-skills`](https://github.com/Decodo/agent-skills) | Teaches coding agents when and how to reach for Decodo |
| [`sdk-python`](https://github.com/Decodo/sdk-python) | Python SDK. Typed targets, sync, async, and batch |
| [`sdk-ts`](https://github.com/Decodo/sdk-ts) | TypeScript SDK. Typed targets across all four endpoints |
| [`sdk-go`](https://github.com/Decodo/sdk-go) | Go SDK. Typed, target-specific parameters |

**Framework and platform integrations**

[`langchain`](https://github.com/Decodo/langchain) (Python) · [`decodo-langchain-ts`](https://github.com/Decodo/decodo-langchain-ts) · [`llama_index`](https://github.com/Decodo/llama_index) · [`ai-sdk`](https://github.com/Decodo/ai-sdk) (Vercel AI SDK) · [`google-adk`](https://github.com/Decodo/google-adk) · [`n8n-nodes-decodo`](https://github.com/Decodo/n8n-nodes-decodo) · [`zapier`](https://github.com/Decodo/zapier) · [`cursor-plugin`](https://github.com/Decodo/cursor-plugin) · [`antigravity-plugin`](https://github.com/Decodo/antigravity-plugin) · [`decodo-openclaw-skill`](https://github.com/Decodo/decodo-openclaw-skill) · [`dsh-web-fetch`](https://github.com/Decodo/dsh-web-fetch)

**Proxy setup examples**

[`Decodo`](https://github.com/Decodo/Decodo) · [`Selenium`](https://github.com/Decodo/Selenium) · [`Puppeteer`](https://github.com/Decodo/Puppeteer) · [`Scrapy`](https://github.com/Decodo/Scrapy) · [`BeautifulSoup`](https://github.com/Decodo/BeautifulSoup) · [`Cheerio`](https://github.com/Decodo/Cheerio)

**Open-source tools built on Decodo**

[`price-agent`](https://github.com/Decodo/price-agent) · [`rank-tracker`](https://github.com/Decodo/rank-tracker) · [`github-research`](https://github.com/Decodo/github-research) · [`hackernews-research`](https://github.com/Decodo/hackernews-research) · [`stackoverflow-trends-monitor`](https://github.com/Decodo/stackoverflow-trends-monitor) · [`gpu-price-tracker`](https://github.com/Decodo/gpu-price-tracker) · [`google-lens-scraper`](https://github.com/Decodo/google-lens-scraper)

---

<p align="center">
  <a href="https://help.decodo.com/docs/introduction">Documentation</a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/api-reference">API reference</a> &nbsp;·&nbsp;
  <a href="https://decodo.com/pricing">Pricing</a> &nbsp;·&nbsp;
  <a href="https://dashboard.decodo.com/">Dashboard</a> &nbsp;·&nbsp;
  <a href="https://help.decodo.com/llms.txt">llms.txt</a>
</p>
