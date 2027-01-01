# Computer Graphics and Data Visualization (C033611(033))

CSVTU, B.Tech Information Technology, Semester VI.
Prepared by Sunil Dewangan, HoD (IT), SSIPMT Raipur.

## Files
| File | Purpose |
|---|---|
| index.html | Course home: brief, outcomes, units |
| unit1.html | Unit I slides with question bank |
| style.css | Styles for the home page |
| favicon.svg | Browser tab icon |
| 404.html | Page-not-found page |
| .nojekyll | Tells GitHub Pages to serve files as they are |

## Deploy on GitHub Pages
1. Create a new public repository, for example `cgdv`.
2. Choose Add file > Upload files, upload all files from this folder to the top level, then commit.
3. Open Settings > Pages. Under Build and deployment choose Deploy from a branch, then `main` and `/ (root)`, and Save.
4. After a minute or two the site is at `https://<username>.github.io/cgdv/`.

## Adding Unit II later
Upload `unit2.html`. In `index.html`, change the Unit II card from
`<div class="unit soon" aria-disabled="true"> ... </div>` to
`<a class="unit live" href="unit2.html"> ... </a>`, and change "Coming soon" to "Open slides".
