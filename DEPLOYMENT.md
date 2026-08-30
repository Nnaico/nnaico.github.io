# Deployment

- If the release adds or changes media, run installed `media-tools`, upload with explicit `--target`, verify generated CDN/R2 URLs, and confirm no raw local media paths are committed.
- Target: GitHub Pages site for `Nnaico/nnaico.github.io`.
- Production URL: `https://nnaico.github.io`.
- Canonical deploy path: push static files to the repository branch configured for GitHub Pages.
- Custom app/legal URLs under this host, such as `/moms/privacy/`, `/moms/terms/`, and `/moms/support/`, are consumed by Nnaico apps.
- No Cloudflare deployment target is configured in this repo.
- If asked to deploy anywhere else, stop and ask before creating a hosting project or changing DNS.
