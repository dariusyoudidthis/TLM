# Topp Level Marketing — Grand Prix Mock Site

Single-file static site. No build step, no dependencies.

## Deploy (fastest → slowest)

**Option 1 — Vercel dashboard (~60 sec, no terminal)**
1. Go to vercel.com/new
2. Drag this folder onto the page (or click "Deploy" on an empty project and upload)
3. Done — you get a live *.vercel.app URL to send

**Option 2 — Netlify Drop (~30 sec)**
1. Go to app.netlify.com/drop
2. Drag this folder onto the page
3. Instant live URL

**Option 3 — GitHub + Vercel (permanent, auto-updates on push)**
    cd tlm-mock-site
    git init && git add . && git commit -m "TLM grand prix mock v3"
    gh repo create tlm-mock-site --private --source=. --push
Then in Vercel: Add New Project → import tlm-mock-site → Deploy (defaults are fine, it's static).

## Notes for the CEO preview
- The A/B/C pill (bottom-right) switches between the three intro concepts + replay
- Analytics numbers in the intro are placeholders
- Best experienced on desktop for cursor effects; mobile fully works (scroll-driven)
