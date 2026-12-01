# FETTYINC — Music Distribution

Independent music distribution platform (no Lovable dependency).

## Stack

- React + TypeScript + Vite
- Responsive CSS interface
- Cloudflare Worker API + D1 database + R2 object storage (configuration required)
- Vercel for frontend hosting

## Local setup

```bash
npm install
npm run dev
```

The first iteration includes a responsive homepage and artist workspace with an interactive release submission form, catalog, analytics overview, and admin preview. This is a functional frontend foundation; production authentication, live distribution to streaming platforms, payments, and royalty accounting require further backend/provider integration. Do not treat demo figures as actual earnings.

For the Cloudflare API, see `worker/README.md`. Configure `VITE_API_URL` to connect a deployed Worker.
