# Lucliva.github.io — Personal Domain Landing

A minimal GitHub Pages repository serving as the landing page for the custom domain **lucliva.me**.

## Overview

This repository hosts a simple placeholder site for Luigi Clivati's personal domain. It serves as a DNS target and future home for personal projects, portfolio, or blog content.

## Current Status

**Active but minimal**: The repository currently contains only:
- `CNAME` file pointing to `lucliva.me`
- Basic `README.md` (this file)

There is no HTML content deployed yet. The domain resolves via GitHub Pages but shows the default GitHub Pages landing or a blank page.

## Purpose

This repository exists to:
1. **Establish domain ownership**: The `CNAME` file connects the custom domain to GitHub Pages
2. **Reserve namespace**: Ensures `lucliva.github.io` and `lucliva.me` are available for future use
3. **Future expansion**: Placeholder for personal website, portfolio, or technical blog

## Domain Configuration

The custom domain **lucliva.me** is configured to point to this GitHub Pages site via DNS records:

```
# DNS Configuration
A     lucliva.me → 185.199.108.153 (GitHub Pages IP)
A     lucliva.me → 185.199.109.153
A     lucliva.me → 185.199.110.153
A     lucliva.me → 185.199.111.153
CNAME www.lucliva.me → lucliva.github.io
```

The `CNAME` file in the root of this repository tells GitHub Pages to serve the site at `lucliva.me`.

## Potential Future Uses

This domain and repository could be developed into:

### Personal Portfolio
- Professional bio and CV
- Project showcase (Salesforce work, side projects, open source contributions)
- Case studies from notable engagements
- Speaking engagements and publications

### Technical Blog
- Articles on Salesforce architecture and best practices
- AI/ML experiments and explorations
- Tutorials on modern web development
- Notes and learnings from technology conferences

### Project Hub
- Links to active GitHub repositories
- Documentation for open source contributions
- Tools and utilities developed for the community

### Resume Site
- Interactive resume/CV
- Contact information and social links
- Downloadable PDF version

## Technology Options

When ready to build out the site, consider:

### Static Site Generators
- **Astro**: Fast, modern, excellent for content-heavy sites (same as Scuola di Ecologia Politica project)
- **Next.js**: React-based with great SEO and performance
- **Hugo**: Blazing fast, minimal dependencies, great for blogs
- **Eleventy**: Simple, flexible, JavaScript-based

### Styling
- **Tailwind CSS**: Utility-first, highly customizable
- **Vanilla CSS**: Maximum control, no dependencies
- **CSS Modules**: Scoped styles with zero runtime

### Hosting
Already configured for **GitHub Pages**:
- Free hosting
- Automatic deployment on push to `main`
- Custom domain support (already configured)
- HTTPS with Let's Encrypt (automatic)

Alternatives if needs grow:
- **Vercel**: Free tier, excellent DX, preview deployments
- **Netlify**: Generous free tier, form handling, serverless functions
- **Cloudflare Pages**: Free, fast global CDN

## Getting Started (When Ready to Build)

To develop the site locally:

```bash
# Clone the repository
git clone https://github.com/Lucliva/Lucliva.github.io.git
cd Lucliva.github.io

# Option 1: Simple static HTML
# Just create index.html and push

# Option 2: Use a static site generator
# Example with Astro:
npm create astro@latest .
npm install
npm run dev

# Build and deploy
npm run build
git add dist/
git commit -m "Deploy site"
git push origin main
```

## Current Repository Structure

```
Lucliva.github.io/
├── .git/           # Git version control
├── CNAME           # Custom domain configuration (lucliva.me)
└── README.md       # This file
```

## Notes

- The domain `lucliva.me` is registered and DNS is configured
- GitHub Pages is enabled on this repository
- No custom content is currently deployed (placeholder only)
- HTTPS is enabled automatically via GitHub Pages
- Last activity: March 2022 (initial setup)

## Contact

For questions about this domain or repository:

**Luigi Clivati**  
- GitHub: [@Lucliva](https://github.com/Lucliva)
- Domain: lucliva.me
- Professional: Salesforce Account Executive

---

**Status**: Placeholder / Reserved  
**Domain**: lucliva.me  
**Last Updated**: March 2022 (initial setup)  
**Next Steps**: Design and deploy personal site content
