# Open Studio website

Static site for https://openstudio.nz (single file: index.html).

## Publish with GitHub Pages
1. Settings > Pages > Source: Deploy from a branch > main > / (root). Save.
2. Under Custom domain enter `openstudio.nz` and save (do this BEFORE changing DNS).
3. At Porkbun add four A records for host `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
4. Add a CNAME record: host `www` pointing to `<your-github-username>.github.io`.
5. Keep the existing Google Workspace MX and TXT records untouched.
6. When DNS has propagated, tick "Enforce HTTPS" in Settings > Pages.

Keep this repository public-site-only: no client, family or tutor data, and no hub spreadsheet.
