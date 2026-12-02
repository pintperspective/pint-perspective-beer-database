# Pint Perspective Free Beer Database

This folder contains a static searchable beer directory built from the supplied Untappd CSV export.

## Files
- `index.html` — complete responsive directory. It includes the beer data and works as a single-file site.
- `beers.json` — separate structured copy of the 1,895 unique beer records for future updates.

## Publish with GitHub Pages
1. Create a GitHub account if needed.
2. Create a **public** repository named `pint-perspective-beer-database`.
3. Upload `index.html` to the repository root (the single-file version is all that is required to publish).
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your site URL will be shown in Settings → Pages.

## Embed in Squarespace
On the Squarespace Beer Reviews page, add a **Code** block, set its mode to **HTML**, and paste:

```html
<iframe
  src="https://YOUR-GITHUB-USERNAME.github.io/pint-perspective-beer-database/"
  title="Pint Perspective Beer Reviews"
  loading="lazy"
  style="width:100%; height:1500px; border:0; display:block;"
></iframe>
```

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. Adjust the height after previewing on desktop and mobile.

## Data notes
- Unique beers are deduplicated by Untappd beer ID.
- Rating is the average of the user's recorded check-in ratings for each beer, rounded to two decimals.
- The page labels the collection as historical check-ins and includes the most recent check-in date in each detail view.
- Untappd photo URLs are shown where present; missing photos use a style-based placeholder.
- This directory is public when deployed with a public GitHub Pages repository. Review the exported personal check-in data before publishing.
- This is a static directory. New beer records require updating the data and redeploying the page; there is no admin dashboard or live database backend in this first version.
