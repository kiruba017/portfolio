# Kiruba P Portfolio

This is a clean portfolio website for Kiruba, ready to host on GitHub Pages.

## Files

- index.html — main portfolio page

## How to deploy on GitHub Pages

1. Create a GitHub repository named kiruba017.github.io or any repository name you prefer.
2. In the repository settings, enable GitHub Pages from the main branch or from the gh-pages branch.
3. Push index.html to the repository root.

### Local setup

`powershell
cd "C:\Users\P.Kiruba\OneDrive\Desktop\kiruba-portfolio"
git init
git add index.html README.md
git commit -m "Initial portfolio site"
`

### Push to GitHub

`powershell
git remote add origin https://github.com/kiruba017/<repo-name>.git
git branch -M main
git push -u origin main
`

4. If using username.github.io, the site will be available at https://kiruba017.github.io.
5. If using another repo name and GitHub Pages is enabled, the site will appear at https://kiruba017.github.io/<repo-name>/.

## Notes

- Rename the file to index.html so GitHub Pages serves it automatically.
- Update the project links and contact details as needed.
