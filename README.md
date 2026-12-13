# alakyadav.com

Personal static website for Alakshendra Singh Yadav, hosted on [Cloudflare Workers (Static Assets)](https://developers.cloudflare.com/workers/static-assets/).

## Structure

```text
├── public/
│   ├── index.html      # Main page
│   ├── 404.html        # Custom 404 page
│   ├── styles.css      # Stylesheet (light/dark theme)
│   ├── favicon.svg     # Monogram favicon
│   ├── robots.txt      # Crawler rules
│   └── _headers        # Security & cache headers
├── wrangler.jsonc      # Cloudflare Workers configuration
└── package.json        # Dev & deploy scripts
```

## Development

```bash
npm install
npm run dev
```

## Deployment

Manual deploy via Wrangler:

```bash
npm run deploy
```

Production is served at [https://alakyadav.com](https://alakyadav.com) (`www.alakyadav.com` 301-redirects to the apex domain).
