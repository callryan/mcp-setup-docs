# Scrapling Integration with OpenClaw

Custom skill implementation after MCP server configuration failed.

## Background

Scrapling is an adaptive Python web scraping framework that bypasses anti-bot systems like Cloudflare Turnstile, tracks elements across website changes, and includes a built-in MCP server. The initial goal was to connect Scrapling's MCP server directly to OpenClaw.

Source: https://github.com/D4Vinci/Scrapling

## What Failed: MCP Server Configuration

OpenClaw 2026.2.26 has strict schema validation that rejects MCP server configuration keys. Every format attempted was rejected:

Attempted configurations in ~/.openclaw/openclaw.json:

1. mcp_servers at root level: rejected by schema validation
2. mcp.servers at root level: rejected by schema validation
3. mcpServers at root level: rejected by schema validation
4. mcp_servers nested under agents: rejected by schema validation
5. mcp.servers nested under agents: rejected by schema validation
6. mcpServers nested under agents: rejected by schema validation

When invalid keys are present, OpenClaw gateway fails to start with timeout errors after 60 seconds. The openclaw doctor --fix command removes invalid keys automatically.

## What Worked: Custom Skill

A Python script registered as an OpenClaw custom skill provides the same scraping functionality without requiring MCP server configuration.

### Step 1: Install Scrapling in a Virtual Environment

```
python3 -m venv ~/.openclaw/scrapling-env
~/.openclaw/scrapling-env/bin/pip install "scrapling[fetchers]"
~/.openclaw/scrapling-env/bin/scrapling install
```

The scrapling install command downloads Chromium and Camoufox browser binaries (several hundred megabytes).

### Step 2: Create the Skill File

File location: ~/.openclaw/skills/scrapling_scraper.py

```python
"""
OpenClaw Skill: Scrapling Web Scraper
Scrapes a URL using Scrapling's StealthyFetcher and returns
the page content as text or filtered JSON.
"""
import sys
import json
from scrapling.fetchers import StealthyFetcher

def scrape(url, selector=None):
    """Scrape a URL and optionally filter by CSS selector."""
    try:
        page = StealthyFetcher.fetch(
            url,
            headless=True,
            network_idle=True
        )
        if selector:
            elements = page.css(selector)
            results = []
            for el in elements:
                results.append({
                    "text": el.text,
                    "html": str(el)
                })
            return json.dumps(results, indent=2)
        else:
            return page.get_all_text()
    except Exception as e:
        return json.dumps({"error": str(e)})

if __name__ == "__main__":
    url = sys.argv[1] if len(sys.argv) > 1 else None
    selector = sys.argv[2] if len(sys.argv) > 2 else None
    if not url:
        print("Usage: python scrapling_scraper.py <url> [css_selector]")
        sys.exit(1)
    print(scrape(url, selector))
```

### Step 3: Test Manually

```
~/.openclaw/scrapling-env/bin/python3 ~/.openclaw/skills/scrapling_scraper.py https://example.com
```

### Step 4: Register with OpenClaw Agent

Send this message through your connected messaging platform (WhatsApp, Telegram, Discord, or Control UI):

```
I have created a Python script at ~/.openclaw/skills/scrapling_scraper.py
that scrapes websites using Scrapling. It takes a URL as the first
argument and an optional CSS selector as the second argument. When I
ask you to scrape a website, use this script by running:
~/.openclaw/scrapling-env/bin/python3 ~/.openclaw/skills/scrapling_scraper.py <url> [selector]
```

OpenClaw stores this instruction in persistent memory. Subsequent conversations will use the script when scraping is requested.

## Key Technical Details

- The StealthyFetcher Response object requires get_all_text() method, not .text property
- The virtual environment Python path must be used: ~/.openclaw/scrapling-env/bin/python3
- headless=True runs the browser without a visible window
- network_idle=True waits for all page resources to load before extracting content
- CSS selector filtering passes only matching elements, reducing output size

## Usage

Through OpenClaw messaging:

Basic scrape:
```
Scrape https://example.com and give me the main content
```

With CSS selector:
```
Scrape https://quotes.toscrape.com using the .quote CSS selector
```

The agent invokes the script, captures stdout, and presents the results.
