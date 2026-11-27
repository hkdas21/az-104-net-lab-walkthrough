# AZ-104 lab walkthroughs: Microsoft Azure Administrator

Interactive lab explainers: a storyline page and, for each lab, a presenter walkthrough and a learner guide in one self-contained page.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The storyline: persona, timeline, before and after, links to each lab |
| `lab-04-implement-virtual-networking.html` | Lab 04: presenter walkthrough and learner guide |
| `sources.md` | Lab version, Microsoft Learn pages and dates read |
| `talk-track.md` | Your script: every line you say aloud is in bold (you can leave it out of the upload) |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are, without Jekyll |

## Open it on your computer

Double-click `index.html`. Everything works offline: no server, sign-in or internet needed.

## Publish it on GitHub Pages

1. On GitHub, select **+** (top right) › **New repository**. Name it, for example, `az-104-lab04-walkthrough`. On GitHub Free the repository must be **public**.
2. In the new repository, select **Add file** › **Upload files**, drag in everything *inside* this folder (not the folder itself) and commit to `main`. Browser uploads take up to 100 files at a time, 25 MiB each.
3. Check that `.nojekyll` arrived (drag and drop can skip hidden files). If it is missing: **Add file** › **Create new file**, name it `.nojekyll`, leave it empty and commit.
4. Go to **Settings** › **Pages**. Under **Build and deployment** › **Source**, select **Deploy from a branch**, choose branch `main` and the root folder (`/`), then **Save**.
5. Wait for the deployment run to finish (it can take up to 10 minutes; you can follow it in the repository's **Actions** tab). Then select **Visit site**.

Your site address follows this pattern: `https://<your-account>.github.io/az-104-lab04-walkthrough/`. The labs are at:

- `https://<your-account>.github.io/az-104-lab04-walkthrough/lab-04-implement-virtual-networking.html`

## Before you share the link

GitHub Pages sites are public on the internet, even when the repository is private (unless your organization publishes privately with GitHub Enterprise Cloud).

- [ ] No customer-confidential data, internal links, learner names, delivery IDs or credentials.
- [ ] The company and persona are fictitious, or the customer agreed to a public page.
- [ ] You stepped through every walkthrough scene and every guide step.
- [ ] The labs still match the official lab version recorded in `sources.md`.

## Update it

Ask Copilot to change the lab content and rebuild, then upload the changed files. When steps change, the lab's version goes up and learners' saved ticks reset cleanly.

Sources for these steps: GitHub Docs (see `sources.md`). Created with AI assistance; reviewed by your trainer.
