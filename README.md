# Sarah Fashions Website

A static storefront website for Sarah Fashions. The current `index.html` is the main site and includes admin/product management plus cart/order logic.

## Current capabilities

- Local browser storage persistence via `localStorage`
- Optional Supabase persistence if you set `SUPABASE_URL` and `SUPABASE_KEY` in `index.html`
- Realtime database support prepared via Supabase subscription

## Required setup

### 1. Supabase setup

1. Create a Supabase project at https://app.supabase.com
2. Go to SQL Editor and run `supabase.sql` from this repository
3. In Supabase > Settings > API, copy your:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
4. Paste those values into `index.html`:
   - `const SUPABASE_URL = 'https://your-project.supabase.co';`
   - `const SUPABASE_KEY = 'your-anon-key';`

### 2. Deploying the website

The site is a static HTML app. You can deploy it using any static hosting provider.

#### Option A: Netlify

1. Create a free Netlify account
2. Connect a GitHub repository or drag-and-drop the project folder
3. Use these settings:
   - Publish directory: `.`
   - Build command: (leave blank)

#### Option B: GitHub Pages

1. Create a GitHub repository and push this folder
2. Enable GitHub Pages from repository settings
3. Set source to `main` branch and root directory

### 3. What to expect

- If Supabase credentials are blank, the site uses localStorage only
- Once Supabase is configured, site state is stored centrally and can receive database updates
- You still need to deploy the files to make the site publicly available

## Useful files

- `index.html` — main site
- `sarahfashionskenya.html` — alternate copy of the site
- `netlify.toml` — Netlify deployment config
- `supabase.sql` — table and policy setup for Supabase

## Notes

If you want, I can also help you connect the site to a GitHub repo and prepare it for Netlify deployment step-by-step.

