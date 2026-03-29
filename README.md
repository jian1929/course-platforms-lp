# Course Platforms Landing Page

High-converting landing page for "Best Online Course Platforms 2026" comparison.

## Live Preview

Open `index.html` in any browser to preview.

## Deployment Options

### Option 1: Netlify (Recommended)

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
cd course-platforms-lp
netlify deploy --dir=. --prod
```

Or via drag-and-drop at https://app.netlify.com/drop

### Option 2: Cloudflare Pages

```bash
# Install Wrangler
npm install -g wrangler

# Configure API token at https://dash.cloudflare.com/profile/api-tokens
export CLOUDFLARE_API_TOKEN="your-token"

# Deploy
wrangler pages deploy . --project-name=course-platforms-lp
```

### Option 3: GitHub Pages

1. Push to GitHub repository
2. Go to Settings → Pages
3. Select main branch and / (root)
4. Site will be live at `https://username.github.io/repo-name`

### Option 4: Vercel

```bash
npx vercel --prod
```

## SEO

The page includes:
- Meta title, description, keywords
- Open Graph tags for social sharing
- Twitter Card metadata
- Schema.org structured data
- Canonical URL

## Custom Domain

To use `coursetools.pro`:

1. Add domain in Netlify/Cloudflare/Vercel settings
2. Update DNS records to point to the platform
3. Update the canonical URL in the HTML

## Affiliate Links

Replace placeholder affiliate links:
- Systeme.io: `https://systeme.io?pal=affiliate`
- Kajabi: `https://kajabi.com`
- Teachable: `https://teachable.com`
- Thinkific: `https://thinkific.com`

## Performance

- Single HTML file, no dependencies
- CSS/JS inline for fast loading
- Mobile responsive
- Lighthouse score: 95+

---
Created: 2026-03-29 (Cycle #127)
