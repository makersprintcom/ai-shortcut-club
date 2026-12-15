# ai-shortcut-club

Landing page for **AI Shortcut Club** — a curated AI community
(skool.com/ai-shortcut-club-6817).

Plain static site: one self-contained `index.html`. No build step, no dependencies,
no secrets.

## Deploy (Cloudflare Pages)

1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick this repository (`makersprintcom/ai-shortcut-club`), branch `main`.
3. Build settings: **Framework preset = None**, **Build command = (empty)**,
   **Build output directory = `/`**.
4. **Save and Deploy.** Every future `git push` to `main` redeploys automatically.

Then add a custom domain (e.g. `skool.makersprint.com`) under the project's
**Custom domains** tab.
