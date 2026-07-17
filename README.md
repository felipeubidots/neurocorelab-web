# neurocorelab-web

One-page landing site for **NeuroCoreLab** — the product. The download button points to the
public product repo: https://github.com/felipeubidots/neurocorelab

> Separate from the product repo on purpose: the product repo is what people clone/download,
> so it stays clean; this repo is only the marketing page.

## Stack
A single self-contained `index.html` (inline CSS + a tiny canvas neuron background). No build
step, no dependencies.

## Deploy on Vercel
Zero-config static site:
1. In Vercel → **Add New → Project → Import** `felipeubidots/neurocorelab-web`.
2. Framework preset: **Other** (static). Build command: none. Output dir: `/` (root).
3. Deploy. Any push to `main` redeploys.

Or from the CLI: `npx vercel` (first run links the project) then `npx vercel --prod`.

## Local preview
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
