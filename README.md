# LLaVA-CG project page

This folder contains the complete static website, including its paper, figures, 20 rotated robot-trial clips, prompt text from the trial log, and matching detection snapshots. It has no build step. GitHub Pages publishes it through the workflow in `.github/workflows/pages.yml`.

## Publish with GitHub Pages

1. Create a **public** GitHub repository for the site. The videos and paper will be publicly downloadable.
2. In PowerShell, open this folder and connect it to the new, empty repository:

   ```powershell
   cd path\to\llava-cg
   git init -b main
   git add .
   git commit -m "Add LLaVA-CG project page"
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```

3. On GitHub, open **Settings → Pages** and select **GitHub Actions** as the deployment source.
4. After the `Deploy GitHub Pages` workflow completes, the page will be available at `https://USERNAME.github.io/REPOSITORY/`.

Each source video is below GitHub's 100 MB per-file limit. The complete repository is about 350 MB, so allow time for the first push. The site can also be opened locally from `index.html` or served from any static web host.
