https://github.com/reyesallen25/job-miner/releases
[![Releases](https://img.shields.io/badge/Releases-Download-blue?logo=github)](https://github.com/reyesallen25/job-miner/releases)

# Job Miner — Real-Time RemoteOK Job Search for Developers

![Remote jobs illustration](https://images.unsplash.com/photo-1529333166437-7750a6dd5a70?auto=format&fit=crop&w=1400&q=80)

Tags: axios, cheerio, express, framer-motion, full-stack, javascript, job-board, job-search, netlify, nodejs, puppeteer, react, remote-jobs, render, tailwindcss, web-scraper

A full-stack job search platform that scrapes RemoteOK in real time. Job Miner runs a Node.js scraper and serves a React UI. The scraper uses Cheerio for fast HTML parsing and Puppeteer for pages that need JavaScript. The UI uses Tailwind CSS and Framer Motion for smooth interactions. The server exposes REST endpoints that the React app queries with Axios.

This repository ships compiled releases. Download and execute the release file from the Releases page above: https://github.com/reyesallen25/job-miner/releases

---

## Badges

[![License MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-16%2B-brightgreen?logo=node.js)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://reactjs.org/)
[![Netlify](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify)](https://www.netlify.com/)
[![Render](https://img.shields.io/badge/deploy-Render-0076FF?logo=render)](https://render.com/)
[![Puppeteer](https://img.shields.io/badge/Puppeteer-headless-red?logo=puppeteer)](https://pptr.dev/)

---

## What Job Miner does

- Scrapes RemoteOK for job postings by keyword.
- Returns structured JSON for direct consumption by a web client.
- Supports both fast HTML scrape (Cheerio) and full render scrape (Puppeteer).
- Offers a React front end with filters, pagination, and saved searches.
- Exposes a simple REST API for integrations and automation.

---

## Highlights

- Real-time scraping flow that minimizes stale results.
- Toggle between Cheerio and Puppeteer modes for speed or accuracy.
- Caching to reduce rate of requests to the source and to improve response time.
- Clear separation between scraper, API, and UI.
- Ready for deployment to Netlify, Render, or any Node host.

---

## Demo assets

Hero screenshot:

![Job Miner UI](https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=1400&q=80)

Search illustration:

![Remote work concept](https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1400&q=80)

---

## Architecture overview

- Client: React + Tailwind CSS + Framer Motion
  - Axios for HTTP requests
  - Local state for search and filters
  - Animated list rendering and skeleton loaders
- Server: Express + Node.js
  - REST endpoints for search, health, and admin
  - Scraper module that switches between Cheerio and Puppeteer
  - Cache layer (in-memory or Redis)
  - Rate limiter to protect source site
- Scraper:
  - Cheerio for static HTML parsing
  - Puppeteer for pages that render client-side
  - Selector maps tuned for RemoteOK
- Storage (optional):
  - Lightweight JSON store or Redis for session caches
  - PostgreSQL or MongoDB if you persist histories or saved searches

Flow:
1. Client requests /api/search?q=keyword
2. Server checks cache
3. If cache miss, server runs scraper
4. Scraper fetches page and parses jobs
5. Server returns structured JSON
6. Client renders results and updates UI

---

## Core features

- Keyword search with fuzzy match
- Filters by role, company, date, tags, and salary tag
- Pagination and infinite scroll
- Save and load searches
- Export results to CSV or JSON
- Health and metrics endpoints for monitoring
- Admin mode to schedule periodic scrapes

---

## Quick start (development)

Prerequisites:
- Node.js 16 or later
- npm or yarn
- Optional: Redis for cache
- Optional: Chrome for Puppeteer if you run with --no-sandbox in certain hosts

Clone repository:
```bash
git clone https://github.com/reyesallen25/job-miner.git
cd job-miner
```

Install server and client dependencies:
```bash
cd server && npm install
cd ../client && npm install
```

Set environment variables (server/.env or system):
- PORT=3000
- CACHE_TTL=300
- USE_PUPPETEER=false
- REDIS_URL=redis://localhost:6379

Start server:
```bash
cd server
npm run dev
```

Start client:
```bash
cd client
npm run start
```

The client runs on a dev server and proxies API calls to the server. The server exposes /api/search that returns job results.

---

## Releases

Compiled builds and packaged releases live here: https://github.com/reyesallen25/job-miner/releases

Download the release file from that URL and execute it. The release will include packaged server and client bundles plus a README with specific run commands for the binary or archive you download.

---

## Configuration

Key env vars

- PORT: Server port (default 3000)
- NODE_ENV: development|production
- CACHE_TTL: Cache time in seconds (default 300)
- REDIS_URL: Redis connection string (optional)
- USE_PUPPETEER: "true" or "false"
- PUPPETEER_HEADLESS: "true" or "false"
- RATE_LIMIT_MAX: Max requests per window
- RATE_LIMIT_WINDOW: Window in seconds
- USER_AGENT: User agent string used by scraper

Example .env:
```env
PORT=3000
NODE_ENV=production
CACHE_TTL=600
USE_PUPPETEER=false
REDIS_URL=redis://127.0.0.1:6379
RATE_LIMIT_MAX=30
RATE_LIMIT_WINDOW=60
USER_AGENT=JobMiner/1.0 (+https://github.com/reyesallen25/job-miner)
```

---

## API

Base: /api

- GET /api/search?q={keyword}&mode={cheerio|puppeteer}&page={n}
  - Returns job listings with metadata.
  - Query params:
    - q (required) — search keyword
    - mode (optional) — prefer "cheerio" or "puppeteer"
    - page (optional) — page number for pagination
  - Response:
```json
{
  "meta": {
    "source": "remoteok",
    "query": "react developer",
    "page": 1,
    "mode": "cheerio",
    "fetchedAt": "2025-08-17T12:00:00Z"
  },
  "jobs": [
    {
      "id": "12345",
      "title": "Senior React Developer",
      "company": "Acme",
      "date": "2025-08-16",
      "tags": ["react", "javascript", "remote"],
      "location": "Worldwide",
      "applyUrl": "https://remoteok.io/remote-jobs/12345",
      "salary": null,
      "description": "Front-end position focusing on React..."
    }
  ]
}
```

- GET /api/job/{id}
  - Returns a single job by ID if available in cache or fetches on demand.

- GET /api/health
  - Simple health check. Returns 200 when server runs.

- POST /api/admin/scrape
  - Admin-only endpoint to trigger scheduled scrapes. Requires an admin token.

- GET /api/metrics
  - Returns basic metrics: requests, cache hits, last scrape time.

---

## Scraper details

Scraper modules sit in server/scraper. The code follows a clear pattern:

1. Fetch the page HTML.
2. If USE_PUPPETEER is true or content requires JS, run Puppeteer to get the fully rendered HTML.
3. Parse with Cheerio using curated selectors.
4. Normalize fields: id, title, company, date, tags, location, applyUrl, description.
5. Deduplicate by job id or applyUrl.
6. Return JSON.

Selectors tuned for RemoteOK
- job card container: article.job
- id: data-id or link path
- title: h2
- company: h3
- date: time or data-time
- tags: .tags a
- applyUrl: .apply a[href]

Puppeteer tips:
- Use headless mode by default.
- Set a custom user agent in header.
- Wait for networkidle2 to ensure page load.
- Limit navigation timeout for speed.
- Use a single browser instance and create pages on demand to reduce cold start.

Cheerio tips:
- Use axios to fetch HTML
- Use response headers to detect charset
- Handle lazy-loaded content that may not be present in static HTML (use Puppeteer in that case)

Cache policy
- Store results for CACHE_TTL seconds.
- Cache by query + mode + page.
- Invalidate cache when admin triggers manual scrape.

Rate limiting
- Rate limit scrape frequency per source.
- Use a token bucket or fixed window limiter to avoid hammering RemoteOK.
- Respect robots and site rules when required.

---

## Data model

Job object:
- id: string
- title: string
- company: string
- date: ISO date string
- tags: string[]
- location: string
- applyUrl: string
- salary: string | null
- description: string (short)
- rawHtml: string (optional, for debugging)

Search results:
- meta: details about the scrape
- jobs: Job[]

---

## Client (React) structure

- src/
  - components/
    - SearchBar
    - Filters
    - JobList
    - JobCard
    - JobDetailModal
    - SavedSearches
  - pages/
    - Home
    - Results
    - Settings
  - hooks/
    - useSearch
    - useDebounce
    - useInfiniteScroll
  - services/
    - api.js (axios wrapper)
  - styles/
    - tailwind.config.js
  - App.jsx

UX patterns
- Debounced search queries to limit requests.
- Placeholder skeletons while waiting for API.
- Framer Motion animations for list transitions.
- Mobile-first responsive layout with Tailwind.

Example client request:
```js
import axios from 'axios';

const search = async (q, page = 1, mode = 'cheerio') => {
  const res = await axios.get('/api/search', { params: { q, page, mode } });
  return res.data;
};
```

---

## Export and integrations

- CSV export:
  - Convert jobs array to CSV with headers: id,title,company,date,tags,location,applyUrl,salary,description
  - Provide export button in UI that triggers server-side CSV generation or client-side conversion.

- Webhooks:
  - Allow user to register a webhook to receive new matches.
  - Implement webhook secret signature verification.

- Scheduler:
  - Server can run scheduled scrapes via cron or hosted job service.
  - Store snapshots in storage or push to webhook.

- Zapier/IFTTT:
  - Provide a simple webhook or RSS to let automation platforms ingest results.

---

## Deployment

Production build steps (example)

Build client:
```bash
cd client
npm run build
```

Serve client as static assets from server:
- Copy client/build to server/public
- Serve with express.static('public')

Start server:
```bash
cd server
NODE_ENV=production npm start
```

Deploy to Render
- Create a web service for server.
- Add build commands to install both server and client dependencies.
- Use environment variables from Render dashboard.

Deploy client to Netlify
- Point Netlify to client directory.
- Add an environment variable for API_ENDPOINT to remote server.

Dockerfile (example)
```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm install --production

COPY . .

ENV NODE_ENV=production
ENV PORT=3000

RUN npm run build-client

EXPOSE 3000
CMD ["node", "server/dist/index.js"]
```

---

## Testing

- Unit test scraper functions using jest and nock to stub responses.
- Mock Cheerio parse results to validate selectors.
- Run integration test against a local HTML fixture.
- Test client components with React Testing Library.
- Use end-to-end tests with Playwright or Cypress for UI flows.

Example test for scraper:
```js
const { parseJobs } = require('./scraper/cheerio');
const fs = require('fs');

test('parse sample jobs', async () => {
  const html = fs.readFileSync('./tests/fixtures/remoteok-sample.html', 'utf8');
  const jobs = await parseJobs(html);
  expect(jobs.length).toBeGreaterThan(0);
  expect(jobs[0]).toHaveProperty('title');
});
```

---

## Performance and scaling

- Use Redis for caching to scale across instances.
- Warm cache for popular queries using scheduled scrapes.
- Apply gzip compression on server responses.
- Limit Puppeteer concurrency. Prefer a queue with worker pool.
- Offload large exports to background jobs.

Scaling pattern:
- Use stateless server instances behind a load balancer.
- Store shared cache in Redis.
- Run a separate worker pool for Puppeteer tasks.
- Run metrics and logging to track scraping health.

---

## Security

- Sanitize scraped HTML before exposing to client.
- Avoid storing sensitive headers or cookies.
- Rate limit public endpoints.
- Protect admin endpoints with tokens and IP restrictions.
- Validate webhook payloads using HMAC or shared secrets.

---

## Legal and ethical scraping

- Respect the target site's robots.txt and terms of service.
- Use respectful rate limits and caching to reduce load.
- Provide an option to link users directly to the original post.
- Include contact info for sites to request removal.

---

## Troubleshooting

- If jobs return empty arrays:
  - Check SELECTORS for RemoteOK. Sites change layout.
  - Try USE_PUPPETEER=true if content loads via JS.
- If Puppeteer fails on host:
  - Ensure correct Chrome binary and flags.
  - Try PUPPETEER_HEADLESS=true and add --no-sandbox when needed.
- If rate limit hits:
  - Increase CACHE_TTL or reduce scraping frequency.
  - Use rotating proxies if you run high volume (follow legal rules).

---

## Admin and maintenance

- Admin panel exposes:
  - Trigger manual scrape
  - View cache stats
  - Manage saved searches
- Logs:
  - Store structured logs with timestamps and request metadata.
  - Track cache hits and misses.
- Monitoring:
  - Expose metrics to Prometheus or simple /api/metrics endpoint.

---

## Contributing

- Fork the repo.
- Create a branch for feature or fix.
- Open a pull request with a clear description.
- Include tests for new scraper selectors and features.
- Keep commits focused and atomic.

Contribution checklist:
- Lint passes
- Tests pass
- Add or update docs for new features
- Respect code style in .editorconfig and eslint

---

## Changelog and Releases

Find packaged builds and release notes here: https://github.com/reyesallen25/job-miner/releases

Download the proper release file and execute it. Each release includes a CHANGELOG with details on fixes and features.

---

## Credits

- RemoteOK for job listing source.
- Cheerio for HTML parsing.
- Puppeteer for headless rendering.
- React and Tailwind CSS for UI.
- Framer Motion for animations.
- Axios for HTTP requests.

---

## License

This project uses the MIT license. See LICENSE file.

---

## Frequently Asked Questions (FAQ)

Q: What mode should I use: Cheerio or Puppeteer?
A: Use Cheerio for speed when the page returns static HTML. Use Puppeteer when the content renders on the client or when Cheerio misses fields.

Q: How do I add a new source?
A: Add a new scraper module. Create selectors and normalization code. Add source name to meta and routing logic. Add tests that include a fixture HTML.

Q: How do I export results?
A: The client can export the current results array to CSV or JSON. You can also call a server endpoint that writes to a file or cloud storage.

Q: Can I run scheduled scrapes?
A: Yes. Either use a cron job or the admin scheduler built into the server. Schedule at a polite interval.

Q: How do I handle captchas?
A: Captchas may block scraping. Use lower frequency or a service that supports legal handling of captchas. Always follow site terms.

---

## Example usage

Search from command line using curl:
```bash
curl "http://localhost:3000/api/search?q=react+developer&mode=cheerio"
```

Sample response truncated:
```json
{
  "meta": {"source":"remoteok","query":"react developer","page":1},
  "jobs":[
    {"id":"4721","title":"Senior React Developer","company":"Acme","applyUrl":"https://remoteok.io/remote-jobs/4721"}
  ]
}
```

Save to file:
```bash
curl "http://localhost:3000/api/search?q=react" -o react-jobs.json
```

---

Download releases and run packaged binary or archive: https://github.com/reyesallen25/job-miner/releases

[![Get Releases](https://img.shields.io/badge/Download%20Release-Job%20Miner-blue?logo=github)](https://github.com/reyesallen25/job-miner/releases)