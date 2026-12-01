# FETTYINC Cloudflare backend scaffold

The Worker includes a health endpoint, a D1 schema, and an R2 binding. **Release writes and reads are intentionally disabled** until sign-in and server-side authorization are implemented, to prevent exposing private artist data through a public API.

Install Wrangler and create a D1 database and R2 bucket in your Cloudflare account. Update `wrangler.toml` with the D1 ID. Apply `schema.sql` using Wrangler. Set `ALLOWED_ORIGIN` to your deployed frontend origin. Deploy the Worker after configuring authentication.

**Important:** Artist identity, authenticated API routes, direct-to-R2 upload security, audio/artwork processing, real distribution-provider integrations, and verified royalty statements remain to be implemented. The frontend is currently a demo/session-state prototype; it does not upload files or send real releases.
