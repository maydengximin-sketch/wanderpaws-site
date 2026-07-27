# WanderPaws Travel Website

Static GitHub Pages package for the travel memory site.

## Files

- `index.html` - main website
- `pawsport-assets/` - image assets used by the site
- `.nojekyll` - disables Jekyll processing on GitHub Pages

## Deploy

After GitHub CLI is authenticated:

```powershell
cd C:\Users\38563\Documents\Codex\2026-07-10\b\outputs\wanderpaws-site
gh repo create wanderpaws-site --public --source . --remote origin --push
```

Then enable GitHub Pages in the repository settings: `Settings` -> `Pages` -> `Deploy from a branch` -> `main` / `/root`.
