# Deploy Austin's Tidal Atlas portfolio to GitHub Pages

This package is ready for the existing `AustinWhittaker/AustinWhittaker.github.io`
repository. It contains a plain static `index.html`, its referenced `assets/`, and
an empty `.nojekyll` file. No application build or dependency installation is needed.
Creating this package does not change the GitHub repository or the live site.

## Update the portfolio that is already live

Use the same checkout and publishing location that worked for your first deployment.
Extract this ZIP and copy its contents into that checkout, replacing `index.html`
and merging/replacing the supplied `assets/`. Keep the repository's `.git` folder.
There is no need to run `git init`, clone again, or change the publishing settings.

From your existing Windows Command Prompt checkout:

```bat
cd /d C:\Users\Austi\OneDrive\Documents\AustinWhittakerPortfolio\AustinWhittaker.github.io
git add -- index.html assets .nojekyll DEPLOY_TO_GITHUB.md
git commit -m "Reorganize Tidal Atlas portfolio"
git push origin main
```

Review `git diff --cached --stat` before committing if you want to confirm the files.
The updated page has the capital AW logo, an island project selector, About Me,
six closed project write-ups, publications, and four unique Dean's List letters.

## Check the existing publishing source

Open the existing repository's **Settings > Pages > Build and deployment**.
Record the current Source, branch, and folder before changing files. Do not assume
the branch is named `main` or that the source folder is the repository root.

- **Deploy from a branch, /(root):** place the package contents at that branch's root.
- **Deploy from a branch, /docs:** place the package contents inside that branch's
  `docs/` folder. Do not delete the configured source folder.
- **GitHub Actions:** inspect the existing workflow first. Its deployed artifact
  must have this package's `index.html` at the artifact root and include `assets/`.
  Preserve the workflow until its role is understood. A buildless portfolio can
  also use branch publishing if you deliberately choose to simplify the setup.

For branch publishing, choose **Deploy from a branch**, the intended existing
branch, and its source folder, then Save. The `.nojekyll` file skips Jekyll processing.

## Replace the entry page while preserving the repository

1. Use the existing repository and keep its Git history. Create a normal working
   branch for the replacement; retain the old commit or create a backup branch/tag
   so the previous site is easy to restore.
2. Extract the ZIP on your computer. Copy **its contents**, not the ZIP itself or
   an extra enclosing folder, into the publishing location identified above.
3. Replace the old entry `index.html` and add/replace the supplied assets. Review
   the diff before committing. Do not clear the repository or delete unrelated
   files, `.git`, workflows, or an existing `CNAME` file. This guide is optional to
   keep in the repository.
4. Check older direct links before removing old pages or downloads. Existing résumé
   URLs, project pages, and bookmarks may need to remain available or be redirected.
   Keep any existing custom-domain configuration unless you intend to change it.
5. Commit the replacement, push the working branch, and merge it into the actual
   publishing branch. Do not force-push or recreate the repository.

Keeping the same existing user-site repository retains the intended address:
https://austinwhittaker.github.io/

## Verify the published result

Check the Pages deployment in Actions, then use **Settings > Pages > Visit site**.
GitHub notes that publishing can take up to ten minutes after a push. Confirm that
the first page is Tidal Atlas, then check the project galleries, capstone section,
larger-image views, contact link, résumé download, and phone layout. A hard refresh
can help when your browser still shows its cached copy of the old page.

The entry file must be named exactly `index.html` and sit at the top level of the
chosen publishing source. If it is nested one folder too deeply, the homepage can
show the old page or a 404. This package contains no design chooser or feedback widget.
The project descriptions and browser interactions work on static hosting; GitHub
Pages does not run the original Python desktop applications or a server backend.

To roll back, revert the replacement commit through ordinary Git history, or
restore the prior files in a new commit and publish that commit. Avoid rewriting
the repository's history.

## Official GitHub documentation

- Publishing source and branch/folder settings:
  https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Static publishing, `.nojekyll`, and publication timing:
  https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- Entry-file location and case-sensitive naming:
  https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites
