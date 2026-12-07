# PortfolioGit

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.0.4.

## Build and serve in production

```bash
npm run serve-prod
```

It will do `ng build --configuration production && npx serve dist/portfolio-git/browser -s`

## Deployment

| Site | Host | Branch | Deploys automatically |
|---|---|---|---|
| [gwengustin.ch](https://gwengustin.ch) | GitHub Pages | `main` | Yes, GitHub Actions on push |
| [workshop.gwengustin.ch](https://workshop.gwengustin.ch) | Netlify | `workshop` | Yes, Netlify on push |

`develop` and feature branches are not deployed.

### gwengustin.ch (GitHub Pages)

Every push to `main` runs [.github/workflows/deploy.yml](.github/workflows/deploy.yml):
`npm ci` → `npm run build` → copy `index.html` to `404.html` (SPA fallback) → publish `dist/portfolio-git/browser`.

- Run it by hand: GitHub → Actions → "Deploy gwengustin.ch" → Run workflow.
- Requires repo Settings → Pages → Source = **GitHub Actions**.
- Custom domain comes from `public/CNAME`.
- No need to build locally or commit a `docs/` folder anymore.

### workshop.gwengustin.ch (Netlify)

Configured in the Netlify UI (not in the repo):

- Production branch: `workshop` (only this branch deploys)
- Build command: `npm run build`
- Publish directory: `dist/portfolio-git/browser`
- Deploy previews: pull requests against `workshop`

`netlify.toml` only contains the SPA redirect (`/* → /`).

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Backlog (todo)

### Content

- Bio
- Semestre 2 DXD project
- SDC
- Drawing maturité
- TM
- Certificat SIR
- Happy Birthday images
- Photo VAST in context
- College + Ortega Schule

### Feat

- email: copy and not open mail software
- Dark mode
- Loader image/video

### Refactor

- all workshop code
- Improve hierarchy of text / sentence summary by projects / tags
- Json for timeline info

### Bug

-
