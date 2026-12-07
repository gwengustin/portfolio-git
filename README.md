# PortfolioGit

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.0.4.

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

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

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
- Breadcrum
- Hover on job/school (click on mobile)
- Title info on mobile
- Dark mode
- Loader image/video
- robot.txt / indexation

### Refactor
- Improve hierarchy of text / sentence summary by projects / tags
- How to import css variables
- Json for timeline info

### Bug

-
