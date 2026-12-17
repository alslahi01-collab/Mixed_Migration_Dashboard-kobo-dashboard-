# DRC Protection & Mixed Migration Dashboard

## Upload to GitHub
1. Unzip this file.
2. Upload all contents to your GitHub repository root: `index.html`, `icons/`, `README.md`, `PROMPT.md`, `connections.example.json`, `.gitignore`.
3. In GitHub: Settings > Pages > Deploy from a branch > main / root. Your dashboard will be at `https://<username>.github.io/<repo>/`.

## Replace icons
Replace any file in `icons/` with your own icon using exactly the same file name. The organization logo for the main title is `icons/logo-main-title.svg`. See `icons/README.md` for the full list and where each icon appears.

## Rebuild prompt
`PROMPT.md` contains the full prompt that reproduces this project, including the Kobo connection with only two text boxes: full data source URL and optional API token.

## Security
Never commit a real Kobo API token to GitHub. `connections.example.json` contains placeholders only.
