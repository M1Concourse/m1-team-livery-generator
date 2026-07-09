# M1 Team Livery Generator

AI-powered fan experience for the American Speed Festival at M1 Concourse.
Fans enter a driver/team name, car number, tagline, and colors, pick a livery
style, and get an AI-generated race car livery image they can share.

Single-file static app — `index.html` contains all HTML/CSS/JS. No build step.

## Stack

- Static HTML/CSS/JS (no framework, no build)
- Image generation: fal.ai `flux-pro/v1.1` (text-to-image)
- Hosting: Vercel
- Source of truth: this GitHub repo
- Embedded on the M1 Concourse site via a HubSpot iframe

## Local preview

Just open `index.html` in a browser, or serve it locally:

```bash
npx serve .
```

## Deploy — GitHub

```bash
cd team-livery-generator
git init
git add .
git commit -m "Team livery generator"
git branch -M main
git remote add origin https://github.com/M1Concourse/m1-team-livery-generator.git
git push -u origin main
```

(Create the empty repo on GitHub first, or swap in whatever repo name/org you want.)

## Deploy — Vercel

**Option A — Vercel dashboard (recommended first time)**
1. https://vercel.com/new
2. Import the GitHub repo you just pushed
3. Framework preset: **Other** (it's a static site — no build command, no output directory needed)
4. Deploy

**Option B — Vercel CLI**
```bash
npm i -g vercel   # if not already installed
cd team-livery-generator
vercel            # first deploy, follow prompts
vercel --prod     # promote to production
```

Every push to `main` will auto-deploy via the GitHub integration once linked.

## Embed in HubSpot

Use an iframe pointed at your Vercel URL, with a small listener so the iframe
resizes itself as the app's steps change height:

```html
<iframe
  id="m1-livery-iframe"
  src="https://YOUR-VERCEL-URL.vercel.app"
  style="width:100%; border:0; min-height:900px;"
  scrolling="no">
</iframe>

<script>
  window.addEventListener('message', function (e) {
    if (e.data && e.data.type === 'm1-livery-height') {
      var frame = document.getElementById('m1-livery-iframe');
      if (frame) frame.style.height = e.data.height + 'px';
    }
  });
</script>
```

Match the pattern used for `go.m1concourse.com/m1-ai-photo-generator` — same
`postMessage` height-reporting approach, just a different message `type`
(`m1-livery-height` instead of `m1-selfie-height`), so both embeds can live on
the same HubSpot page without colliding.

## Notes / known items

- The fal.ai key is embedded client-side in `index.html`, matching the other
  M1 fan-experience apps (Fan Selfie Generator, Grid Card Generator, etc.).
- If you rename the Vercel project or move to a custom domain, only the
  HubSpot iframe `src` needs updating — nothing in the app itself is
  environment-specific.
