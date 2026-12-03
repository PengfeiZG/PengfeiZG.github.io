# pengfeizg.github.io

Personal portfolio site for Peng Fei Zhang: security operations, incident response and detection projects.

Live at https://pengfeizg.github.io

## Files

- `index.html`: the whole site (HTML, CSS and JavaScript in one file, no build step)
- `resume.pdf`: linked from the "Resume (PDF)" button

## Publish on GitHub Pages

1. Create a public repository named exactly `PengfeiZG.github.io`.
2. Upload `index.html`, `resume.pdf` and this README to the root of the repository.
3. In the repository, open Settings > Pages and set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site goes live at https://pengfeizg.github.io within a minute or two.

## Updating

Edit `index.html` directly. Projects are under `<section id="projects">`. The two featured projects use `<article class="feature">`, and the rest are `<li class="row">` entries. To replace the resume, upload a new file with the same name, `resume.pdf`.
