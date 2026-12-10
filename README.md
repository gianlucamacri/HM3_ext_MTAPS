# HM3 journal manuscript

This repository contains the paper and Online Resource 1 for *Description Construction and Instance Discrimination in Multimedia Exhibition Retrieval*. The paper starts at `main.tex`, and the supplement starts at `supplement.tex`. The Springer Nature class, bibliography style, rendered figures, tables, and supplementary captions are included.

## Build locally

Run these commands from the repository root with a TeX Live installation that includes latexmk and BibTeX.

```sh
latexmk -pdf -halt-on-error main.tex
latexmk -pdf -halt-on-error supplement.tex
```

In the full research workspace, `make manuscript` and `make supplement` from the parent directory write the PDFs to `build/`.

## Connect to Overleaf

If this checkout has no remote, run `git remote add origin <private-github-repo-url>` with your repository's clone URL. Run `git push -u origin main` to publish the branch there.

1. Link your GitHub account in Overleaf's account settings, then choose **New Project → Import from GitHub** and select the manuscript repository. GitHub synchronization requires Overleaf Premium. [Overleaf GitHub synchronization](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization)
2. Set **Main document** to `main.tex` and **Compiler** to **pdfLaTeX**, then recompile. To download the supplement, temporarily compile `supplement.tex` and then select `main.tex` again. [Overleaf main document settings](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)
3. Use **Share** to invite your collaborator by email. Choose **Viewer** for reading or **Reviewer** for feedback. [Overleaf sharing permissions](https://docs.overleaf.com/collaborating/sharing-a-project)
4. Use **Integrations → GitHub** to pull GitHub commits into Overleaf or push Overleaf edits to GitHub. Pull those edits locally before editing the same sections. Overleaf warns that pulling from GitHub can displace or remove comments and tracked changes, so coordinate pulls around active review. [Overleaf GitHub synchronization](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization)

For a one-time review copy, run `git archive --format=zip -o ../hm3-overleaf.zip HEAD` after committing the version to share, then use **New Project → Upload Project**. The uploaded project is a snapshot. [Overleaf project upload](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project)
