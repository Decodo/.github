## The web data layer for developers and AI agents

Decodo gives you two things: **proxies** you route your own traffic through, and the
**Web Data API**, a managed endpoint that handles rotation, JavaScript rendering, and
anti-bot work for you. 115M+ residential IPs, 195+ locations, 99.99% success rate.

Free plan: up to 10K requests a month, no credit card required.

[Get started](https://dashboard.decodo.com/) · [Documentation](https://help.decodo.com/docs/introduction) · [Web Data API](https://help.decodo.com/docs/web-data-api-introduction) · [Discord](https://discord.com/invite/r3aGGJF5tZ)

---

### One API key, four endpoints

| If you need to… | Call | You get |
|---|---|---|
| Read one page, including from sites that block plain requests | `/scrape` | HTML or Markdown for any URL; parsed JSON for 100+ supported targets |
| Get live search results as data | `/search` | Search results as JSON |
| Find a site's URLs before you read them | `/map` | Up to 100,000 URLs as JSON |
| Pull a whole site section | `/crawl` | Markdown or HTML per page, up to 10,000 pages, async |

Every endpoint runs on Decodo's own proxy and anti-bot infrastructure, so an agent can reach
sites that block plain requests without wiring in a second provider. You pay only for
successful requests.

```bash
curl -X POST 'https://data.decodo.com/v1/scrape' \
  -H 'Authorization: Bearer <API_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://ip.decodo.com", "markdown": true}'
```

---

### Pick your entry point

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

**Your own proxy traffic** — residential, mobile, ISP, or datacenter

```bash
curl -U 'USERNAME:PASSWORD' -x gate.decodo.com:7000 https://ip.decodo.com/
```

---

### Repositories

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

### Links

[Documentation](https://help.decodo.com/docs/introduction) · [API reference](https://help.decodo.com/api-reference) · [Pricing](https://decodo.com/pricing) · [Dashboard](https://dashboard.decodo.com/) · [Discord](https://discord.com/invite/r3aGGJF5tZ) · [llms.txt](https://help.decodo.com/llms.txt)

Decodo was formerly Smartproxy. Same infrastructure, same proxy pools, operating since 2018.
