# Publish this project with GitHub Pages

1. Sign in to GitHub and create a **new public repository**.
2. Give the repository a name, such as `shipment-summary`.
3. Upload these five files into the repository's top level:
   - `index.html`
   - `shipment_summary.py`
   - `orders.csv`
   - `README.md`
   - `PUBLISHING.md`

   Do not put them inside a subfolder. `index.html`, `shipment_summary.py`, and `orders.csv` must be beside one another.

4. Open the repository's **Settings**.
5. Select **Pages** from the sidebar.
6. Under the build and deployment settings, choose **Deploy from a branch**.
7. Set the branch to **main**.
8. Set the folder to **/ (root)**.
9. Select **Save**.
10. Wait for GitHub Pages to publish the site. Return to the Pages settings and open the published link shown there.

## Troubleshooting

### A file is missing

Check that the names are exactly `index.html`, `shipment_summary.py`, and `orders.csv`. Check that all five files are at the repository's top level, not inside another folder. Refresh the published page after correcting the files.

### My changes do not appear yet

Wait a few minutes for GitHub Pages to deploy the latest commit, then refresh the page. If the old version still appears, do a hard refresh or open the link in a private/incognito window. Also check that your changes were committed to the `main` branch.
