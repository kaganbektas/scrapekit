# ScrapeKit

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED.svg)](https://hub.docker.com)

A lightweight, self-hosted web scraping API with a built-in headless browser. Extract articles, collect links, and capture screenshots — all through a clean REST API or web UI.

---

## Quick Start

```console
docker run -d -p 4000:4000 --name scrapekit scrapekit:latest
```

Open [http://localhost:4000](http://localhost:4000) in your browser.

---

## Why ScrapeKit?

Most scrapers break on JavaScript-heavy pages, paywalls, or cookie banners. ScrapeKit ships with a full headless browser (Playwright) so it handles all of that out of the box.

- **Headless browser included** — Renders JavaScript, handles popups, bypasses cookie walls
- **Reader mode** — Extracts clean article text using Mozilla's Readability algorithm
- **REST API** — Simple endpoints, minimal config, easy to integrate
- **Web dashboard** — Debug and test your queries visually (dark mode supported)
- **Link discovery** — Extract news/article links from any page
- **Screenshots** — Capture full-page or viewport screenshots on demand
- **Caching** — Built-in result caching to avoid redundant requests
- **Proxy support** — HTTP, SOCKS4, SOCKS5
- **Session control** — Incognito or persistent browser sessions
- **Lightweight delivery** — Single Docker image, runs anywhere

---

## Installation

### Docker (Recommended)

```bash
docker pull scrapekit:latest
```

### Setup Directories

ScrapeKit needs two directories for data persistence:

```bash
# Create directories
mkdir -p data scripts

# Set permissions (Linux only — skip on macOS)
chown 1001:1001 data/ scripts/
```

| Directory | Purpose |
|-----------|---------|
| `data/` | Browser sessions & cached results |
| `scripts/` | Custom JS scripts for page injection |

### Run

```bash
docker run -d -p 4000:4000 \
  -v $(pwd)/data:/home/app/data \
  -v $(pwd)/scripts:/home/app/scripts \
  --name scrapekit scrapekit:latest
```

Check logs:
```bash
docker logs -f scrapekit
```

---

## Configuration

All settings are passed as environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `HOST` | Bind address | `0.0.0.0` |
| `PORT` | Server port | `4000` |
| `LOG_LEVEL` | `debug`, `info`, `warning`, `error` | `info` |
| `BROWSER_ENGINE` | `chromium`, `firefox`, or `webkit` | `chromium` |
| `MAX_TABS` | Max concurrent browser tabs | `15` |
| `SCREENSHOT_FORMAT` | `jpeg` or `png` | `jpeg` |
| `SCREENSHOT_QUALITY` | Quality 0-100 | `85` |
| `WORKERS` | Server worker count | `2` |
| `AUTH_FILE` | Path to `.htpasswd` file | `/.htpasswd` |

### Example `.env`

```ini
LOG_LEVEL=info
BROWSER_ENGINE=chromium
MAX_TABS=20
SCREENSHOT_FORMAT=jpeg
SCREENSHOT_QUALITY=90
WORKERS=4
```

```bash
docker run -d --env-file=.env -p 4000:4000 \
  -v $(pwd)/data:/home/app/data \
  -v $(pwd)/scripts:/home/app/scripts \
  --name scrapekit scrapekit:latest
```

---

## Authentication

Protect your instance with HTTP Basic Auth:

```bash
# Create credentials file
htpasswd -cbB .htpasswd admin your_password

# Add more users
htpasswd -bB .htpasswd viewer viewer_pass
```

Mount it:
```bash
docker run -d -p 4000:4000 \
  -v $(pwd)/data:/home/app/data \
  -v $(pwd)/.htpasswd:/.htpasswd \
  --name scrapekit scrapekit:latest
```

---

## SSL / HTTPS

Generate a self-signed certificate (for development):

```bash
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout key.pem -out cert.pem -days 365 \
  -subj '/CN=localhost'
```

Mount certificates:
```bash
docker run -d -p 4000:4000 \
  -v $(pwd)/cert.pem:/.ssl/cert.pem \
  -v $(pwd)/key.pem:/.ssl/key.pem \
  --name scrapekit scrapekit:latest
```

ScrapeKit automatically switches to HTTPS when certificates are detected.

---

## API Reference

### `GET /api/extract?url=...`

Extracts article content from a URL.

```bash
curl "http://localhost:4000/api/extract?url=https://en.wikipedia.org/wiki/Web_scraping"
```

#### Parameters

**Extraction Settings**

| Param | Description | Default |
|-------|-------------|---------|
| `url` | Target page URL | *required* |
| `cache` | Use cached result if available | `false` |
| `full-content` | Include raw HTML in response | `false` |
| `screenshot` | Capture page screenshot | `false` |
| `inject` | Custom JS files to inject (comma-separated) | — |
| `inject-timeout` | Wait after injection (ms) | `0` |

**Browser Settings**

| Param | Description | Default |
|-------|-------------|---------|
| `incognito` | Use incognito context | `true` |
| `timeout` | Navigation timeout (ms) | `60000` |
| `wait-until` | Wait event: `load`, `domcontentloaded`, `networkidle` | `domcontentloaded` |
| `delay` | Wait before parsing (ms) | `0` |
| `viewport-width` | Browser width (px) | — |
| `viewport-height` | Browser height (px) | — |
| `device` | Emulate device | `Desktop Chrome` |
| `scroll` | Scroll down pixels before capture | `0` |
| `user-agent` | Custom User-Agent | — |
| `locale` | Browser locale (e.g. `tr-TR`) | — |
| `timezone` | Timezone ID (e.g. `Europe/Istanbul`) | — |

**Proxy Settings**

| Param | Description | Default |
|-------|-------------|---------|
| `proxy` | Proxy URL (http/socks5) | — |
| `proxy-bypass` | Domains to skip proxy | — |
| `proxy-user` | Proxy username | — |
| `proxy-pass` | Proxy password | — |

**Parser Settings**

| Param | Description | Default |
|-------|-------------|---------|
| `max-elements` | Max DOM elements to parse (0 = unlimited) | `0` |
| `top-candidates` | Candidates for content detection | `5` |
| `min-chars` | Minimum content length | `500` |

#### Response

```json
{
  "title": "Web scraping",
  "author": null,
  "content": "<div>...</div>",
  "textContent": "Web scraping is...",
  "excerpt": "Article about web scraping techniques",
  "siteName": "Wikipedia",
  "lang": "en",
  "length": 15420,
  "url": "https://en.wikipedia.org/wiki/Web_scraping",
  "domain": "wikipedia.org",
  "date": "2026-03-13T12:00:00Z",
  "screenshot": "/results/abc123/screenshot.jpg",
  "meta": {
    "og:title": "Web scraping",
    "og:description": "..."
  }
}
```

### `GET /api/links?url=...`

Discovers article/news links from a page.

```bash
curl "http://localhost:4000/api/links?url=https://news.ycombinator.com"
```

| Param | Description | Default |
|-------|-------------|---------|
| `min-text-length` | Min anchor text length | `40` |
| `min-words` | Min word count in anchor | `3` |

#### Response

```json
{
  "url": "https://news.ycombinator.com",
  "domain": "ycombinator.com",
  "title": "Hacker News",
  "links": [
    {
      "href": "https://example.com/article",
      "text": "Interesting Article Title Here"
    }
  ],
  "date": "2026-03-13T12:00:00Z"
}
```

### Error Response

```json
{
  "error": [
    {
      "type": "navigation_error",
      "message": "Page failed to load within timeout"
    }
  ]
}
```

---

## Cache Management

Cached results are stored in `data/_cache`. Clean up old entries:

```bash
# Delete cache older than 7 days
find /path/to/data/_cache -ctime +7 -delete
```

---

## Docker Compose

```yaml
version: '3.8'
services:
  scrapekit:
    image: scrapekit:latest
    container_name: scrapekit
    ports:
      - "4000:4000"
    environment:
      - LOG_LEVEL=info
      - BROWSER_ENGINE=chromium
      - MAX_TABS=20
    volumes:
      - ./data:/home/app/data
      - ./scripts:/home/app/scripts
    restart: unless-stopped
```

```bash
docker compose up -d
```

---

## Supported Platforms

- `linux/amd64`
- `linux/arm64`

---

## License

MIT

---

**Author:** [Alpkagan Bektas](https://github.com/kaganbektas)
