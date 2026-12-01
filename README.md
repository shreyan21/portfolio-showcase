# Utkarsh — standalone portfolio

A recruiter-facing portfolio built with React and Vite and hosted on GitHub Pages. It covers my production support experience and the AWS CI/CD project.

- [Open the live portfolio](https://shreyan21.github.io/portfolio-showcase/)
- [Browse the full-stack project and deployment notes](https://github.com/shreyan21/CI-CD-project)
- [Inspect the recorded successful AWS deployment](https://github.com/shreyan21/CI-CD-project/actions/runs/42828479298)

The public site runs independently on GitHub Pages. The EC2 demo is offline, and the recorded run shows the earlier deployment.

## Preview locally

Use Node.js 24 LTS (Node 22.12 or newer also works).

```bash
npm ci
npm run dev
```

For the actual production build:

```bash
npm run build
npm run preview
```

`dist/` contains the deployable website. Serve it through HTTP, rather than opening `index.html` as a local file. Navigation uses page anchors, so GitHub Pages needs no route rewrites or custom 404 page. Relative asset URLs support both a user site and a repository subdirectory.

## GitHub Pages deployment

The **Publish portfolio to GitHub Pages** workflow builds `dist/` and deploys it on pushes to `main`. To redeploy manually, run the workflow from the Actions tab. The repository uses **Settings → Pages → Source → GitHub Actions**.

## Update the content

- `src/data/portfolio.json`: static profile, skills, experience, education and credentials. See `CONTENT-SOURCES.md` for the public LinkedIn alignment.
- `src/App.jsx`: project narrative, delivery walkthrough, contact links and page layout.
- `src/styles.css`: design tokens, responsive layout and reduced-motion support.
- `public/fonts/`: self-hosted typefaces with their licenses. No font service is needed at runtime.

The AWS diagram describes the original full-stack CI/CD project linked on the page. This separate showcase does not connect to its backend. The admin screen and database editing are outside this static site's scope. Change the JSON and rebuild to update the displayed content.

## Independence

This folder is a separate frontend project. It contains no copy of the original Git history, runtime secrets, backend, Docker files or AWS deployment workflow. Its page links point to the existing public project for recruiters to inspect. Those links do not modify it.
