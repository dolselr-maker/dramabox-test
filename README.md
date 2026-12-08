# DramaBox test site for Render

Purpose: test whether an `onrender.com` subdomain opens on the user's phone
WITHOUT a VPN (his ISP blocks `workers.dev`; a `pages.dev` proxy already
exists for the app API).

Self-contained snapshot: `public/index.html` (Arabic RTL, Reelslap theme:
shelves الأحدث/الرائج/مدبلج/تصفح الكل, local search, series view, episode
grid with gold locks, player 540p-first + quality menu 540/720/1080 +
auto-fallback + retry) + `public/data.json` (55 series / 3019 episodes,
embedded snapshot). Posters and MP4 video are direct external URLs.
Zero dependencies: `server.js` (Node ≥18) serves `public/`, `/healthz`,
gzip for HTML/JSON, binds `0.0.0.0:$PORT`.

Local check: `PORT=10000 node server.js` then open `http://localhost:10000/`.

## Deploy routes (free tier only — never enter payment details)

Render has **no direct code-upload** route. Every route needs the code (or
image) hosted somewhere Render can pull from:

1. **Public Git repo URL (recommended, no GitHub account needed for the
   user)** — Render Dashboard → New → Web Service → paste a *public* Git
   repository URL. Manual deploys only (no auto-deploy for public-URL
   services). Settings: Runtime Node, Build Command
   `echo "no build step"`, Start Command `node server.js`,
   Instance Type **Free**, Health Check Path `/healthz`.
   The bundle must first be pushed to some public repo (GitHub/GitLab/
   Bitbucket/Codeberg — any publicly cloneable HTTPS git URL).
   Alternatively New → Blueprint with the repo: `render.yaml` in this folder
   already pins `plan: free`.
2. **Connected Git provider** — user authorizes GitHub/GitLab/Bitbucket in
   Render, picks the repo. Enables auto-deploys. Needs the user's provider
   account + a repo containing this bundle.
3. **Render API** — `POST https://api.render.com/v1/services` with a Render
   API key (Account Settings → API Keys) + workspace/owner ID. Still needs
   a repo URL (or image) in the payload — the API does not accept code
   uploads. Useful to create the service from this VM once a public repo
   URL exists, without dashboard clicks.
4. **Prebuilt Docker image** — New → Web Service → Existing Image, e.g.
   `docker.io/<user>/dramabox-test:latest`. Needs the image pushed to a
   registry Render can reach (public image from any registry; private only
   Docker Hub/GHCR/GitLab/Google Artifact/AWS ECR with credentials).
   Manual redeploys only.
5. **Deploy hooks** — only *trigger* a redeploy of an existing service
   (secret URL in service Settings); they cannot create a service or
   upload code.

Static-site alternative: the same `public/` folder can be a free Render
Static Site (publish path `public`, no build command), but it still needs
a Git repo source, so the Web Service route above is equivalent effort and
keeps `/healthz`.

## Notes

- Free web services spin down after ~15 min idle; first open after sleep
  takes ~1 minute. Static sites do not spin down — if cold starts annoy,
  switch to Static Site with the same repo.
- Do not touch the unrelated existing service `trace-social-staging-admin`.
- Snapshot data ages: stream URLs are long-lived/unsigned, but new series
  won't appear until `public/data.json` is refreshed and redeployed.
