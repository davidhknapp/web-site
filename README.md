# davidknapp.net

Static site for David H. Knapp, PhD. Plain HTML, CSS and JS, no build step.

## How changes go live
- `staging` branch: deploys to `/staging/` on the server (staging.davidknapp.net once that subdomain points there).
- `main` branch: deploys to the live site.
- Deploys run in GitHub Actions (`.github/workflows/deploy.yml`) and upload only changed files over FTPS.

## Repository secrets (Settings > Secrets and variables > Actions)
- `FTP_SERVER`: the FTP host from cPanel (for example ftp.davidknapp.net)
- `FTP_USERNAME`: an FTP account rooted at the site's public_html folder
- `FTP_PASSWORD`: that account's password

## Layout
- `index.html`: home page
- `assets/`: images, video posters, CV PDF
