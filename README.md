# stephanepia.com

Static site served by Cloudflare Workers (static assets, no server code).

- `public/` holds the website files. Edit them, then deploy.
- `wrangler.jsonc` tells Cloudflare where the files are. The `name` must match the Worker's name in the dashboard.

Deploy from a terminal: `npx wrangler deploy`
Or connect this repository to the Worker in the Cloudflare dashboard (Settings > Builds) to deploy on every push.
