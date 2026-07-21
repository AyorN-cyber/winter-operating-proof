# Ayomide — Winter Companies Operating Proof

A static, responsive proof-of-work microsite. No framework or build process is required.

## Files

- `index.html` — the full site
- `assets/Ayomide_Olabisi_CV.pdf` — downloadable CV
- `vercel.json` — clean URLs and basic security headers

## Deploy to Vercel from GitHub

1. Create a new GitHub repository, for example `winter-operating-proof`.
2. Upload the entire contents of this folder to the repository root.
3. In Vercel, choose **Add New → Project**.
4. Import the GitHub repository.
5. Leave **Framework Preset** as **Other**.
6. Leave **Root Directory** as `./`.
7. Do not add a build command or output directory.
8. Click **Deploy**.
9. Use the generated `vercel.app` URL in the follow-up email.

Every future push to the repository will trigger a new deployment.

## Local preview

Open `index.html` directly in a browser, or run a simple local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
