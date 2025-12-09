# Deployment Guide

Steps to deploy to Vercel from your machine (PowerShell):

1. Install the Vercel CLI (if not installed):

```powershell
npm i -g vercel
```

2. Log in to Vercel:

```powershell
vercel login
```

3. From the project folder, deploy (interactive):

```powershell
cd 'c:\Users\skara\basicsurveyform'
vercel --prod
```

4. To deploy under a specific team non-interactively, use the team slug with `--scope`:

```powershell
vercel --prod --name basicsurveyform --scope your-team-slug --confirm
```

Troubleshooting

- 404s for `/api/v2/projects/<name>?teamId=...` come from Vercel's dashboard/API when it can't find a project with that name under the specified team. Ensure you deploy under the same account/scope visible in the dashboard. Use `--scope` to select the correct team when deploying.
- If the dashboard shows a project but the API still 404s, confirm the team slug and that you have appropriate permissions.
- The repo includes `index.html` (root) and `survey.html`. Vercel serves `index.html` by default; `vercel.json` is present to route `/` to `survey.html` if you prefer that.
- Console warnings about `zustand` or other third-party bundles may come from dependencies you don't control; update those dependencies or ignore until they're updated upstream.
- The "resource preloaded but not used" warning usually relates to incorrect `as` attributes on `<link rel="preload">` or preloading resources that are not used immediately. In this project only Google Fonts links are used (via standard stylesheet link), which is fine.

If you want, I can try deploying for you — but I'll need you to run `vercel login` locally because I can't access your Vercel credentials from here.
