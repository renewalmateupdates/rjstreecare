# RJ's Tree Care website

Plain HTML, CSS and JavaScript for [rjstreecare.com](https://rjstreecare.com). No framework and no build tools: each page is a file.

## Where it runs

Since December 25, 2026 the pages, photos and videos come from a free Cloudflare Worker called `rjstreecare`. Cloudflare serves plain files for free, with no limit on visits. The settings are in `wrangler.jsonc`, and the small Worker in `cloudflare/worker.mjs` handles the videos, the contact form and the front page.

The contact form (`/api/contact`) still runs at Vercel until its mail password is saved at Cloudflare. Two routes at Cloudflare send `/api/*` there. Once `CONTACT_EMAIL_APP_PASSWORD` is saved as a secret on the Worker, take those two routes away and send one test message.

The domain is registered at Porkbun, and Cloudflare holds its records. The mail records belong to Zoho: leave them alone.

## Putting a change up

1. Change the page and merge it to `master`. Vercel builds it by itself, which keeps the spare copy up to date.
2. Put the same version on Cloudflare: `npx wrangler deploy` from this folder. It copies the site into `dist/` first (`cloudflare/build.mjs`), so notes and code never end up public.
3. Open the page you changed on [rjstreecare.com](https://rjstreecare.com).

A new page needs a line in `sitemap.xml`. A new kind of file at the top level has to be added to `cloudflare/build.mjs`, or Cloudflare won't have it.

## Going back

The domain's own records still name Vercel. In Cloudflare, open the domain, then Workers Routes, and remove `rjstreecare.com/*` and `www.rjstreecare.com/*`. Vercel answers again within seconds. This was tried for real on December 25, 2026, with no failed visit.

This only works while the Vercel project exists.
