# Mullon Clark — Personal Portfolio

This project is the first version of the personal portfolio assignment. The assignment-named site folder is [`clark-project-1/`](./clark-project-1/); it contains the main `index.html`, the `styles/` CSS directory, and the `assets/` static-resource directory.

## Preview locally

Open `clark-project-1/index.html` in a browser, or serve the folder from the repository root with:

```sh
python3 -m http.server 3000 --directory clark-project-1
```

The site uses plain HTML and CSS and does not require a package install or JavaScript build step.

## Personalize before submitting

The About, learning areas, and project descriptions in `clark-project-1/index.html` are an adaptable first draft. Replace the contact note with a real email address or profile link before publishing, add verified project examples as they are available, and replace the abstract hero treatment with a profile photograph only if you want to include one. Keep the relative asset and stylesheet paths so the site remains portable to a GitHub Pages project URL.

The assignment also calls for a GitHub repository with at least 10 commits, deployment to GitHub Pages, and submission of the published URL and repository URL through the Google Form in the assignment brief. Those external steps are not performed by this local project setup.


## GitHub Pages setup

The workflow in `.github/workflows/pages.yml` publishes only `clark-project-1/`. It is intentionally `workflow_dispatch`-only so pushing source does not unexpectedly make the portfolio public. After the profile and contact content are ready and publication is approved, choose **Deploy portfolio to GitHub Pages** in the repository’s Actions tab; the repository must have Pages configured to use GitHub Actions. Keep stylesheet and asset links relative so the page works under the repository URL.

The assignment also asks for at least 10 meaningful commits. Avoid empty or duplicate commits; use concise messages that describe actual project milestones.
