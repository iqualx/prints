# prints.scrapbyte.com

Static download page for 3D print files. Hosted on a Cloudflare Worker (static assets only) that auto-deploys from this repo.

## Add a new print
1. Make a folder under `public/files/<name>/` and drop in the files plus a `preview.png`.
2. Add an entry to `public/prints.json` (copy the existing one).
3. Commit/push. Cloudflare redeploys automatically.

Single files must be under 25 MiB (Workers static asset limit).
