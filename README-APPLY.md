# Fluxmind Astro Blog Pack

This pack replaces the default Astro starter branding and adds:
- Navigation tabs: Microsoft 365, Security, Adoption
- Modern Fluxmind blog landing page
- Category pages for each tab
- 2 blog posts under each section
- No 'Astro Blog' text in the top-left corner

Apply from your Mac Terminal:

```bash
cd ~/Desktop/fluxmind-blog
rm -f src/content/blog/*.md
unzip -o ~/Downloads/fluxmind-astro-blog-pack.zip
rm -rf .astro dist
npm run dev
```

Then open:

http://localhost:4321

If it works:

```bash
npm run build
git add .
git commit -m "Customize Fluxmind blog"
git push origin main
```
