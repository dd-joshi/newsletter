# Gujarati newsletter

A Gujarati school newsletter editor with A4 preview, photos, JSON project files, and printing to PDF.

The app runs entirely in the browser. No database, backend, environment variables, or runtime secrets are required. Save your work with **પ્રોજેક્ટ સાચવો**; projects are downloaded as JSON files and can be reopened with **પ્રોજેક્ટ ખોલો**. To create a PDF, use **PDF બનાવો** and select your browser's Save as PDF destination.

## Deploy to Cloudflare Workers

This repository uses [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/get-started/). Only `public/` is deployed. The application is `public/index.html`, so it opens at the root URL. The original `/Gujarati_Mukhpatrak.html` URL redirects to `/`.

1. Open **Workers & Pages** in the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Select **Create application**, connect GitHub, and select `dd-joshi/newsletter`.
3. Configure the deployment as follows:

   | Setting | Value |
   | --- | --- |
   | Worker name | `newsletter` |
   | Production branch | `main` |
   | Root directory | Repository root; leave the default |
   | Build command | Leave blank; no build step is needed |
   | Deploy command | `npm run deploy` |
   | Environment variables / secrets | None |

4. Deploy and open the `workers.dev` URL provided by Cloudflare.

The Worker name must match `name` in `wrangler.jsonc`. If you choose another name, update that file before deploying. The `.node-version` file selects Node.js 24 for dependency installation. Wrangler is pinned through `package-lock.json`.

Cloudflare manages the GitHub connection and build settings in its dashboard; `wrangler.jsonc` configures the deployed assets. See [Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/).

## Local preview and CLI deployment

Use Node.js 24, then run:

```sh
npm ci
npm run dev
```

Open the local URL printed by Wrangler. To validate the deployment configuration without publishing:

```sh
npm run check
```

To deploy from your computer:

```sh
npx wrangler login
npm run deploy
```

## Cloudflare Pages alternative

If you prefer [Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/), import this repository through **Continue to Pages** and use:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | `None` |
| Root directory | Repository root; leave the default |
| Build command | `exit 0` |
| Build output directory | `public` |
| Environment variables / secrets | None |

Pages publishes the same `public/` directory and supports its redirects and custom 404 page. Use the Pages Git integration for this option; `npm run deploy` targets Workers.

## Editing

Edit `public/index.html` to update the app. Its styles and JavaScript are self-contained. Keep deployable files inside `public/` and development configuration outside it.
