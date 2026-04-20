# Zipline Supplier Selection Dashboard

GitHub Pages-ready package for publishing the Supplier Selection Dashboard.

## Folder structure

```
zipline_github_publish_package/
├── index.html
├── data/
│   ├── supplier_raw_data.json
│   └── supplier_raw_data.xlsx
└── README.md
```

## What each file is for

- **index.html** — main dashboard file to publish on GitHub Pages.
- **data/supplier_raw_data.json** — raw supplier dataset backup for future dashboard updates and rebuilds.
- **data/supplier_raw_data.xlsx** — editable Excel backup of the same supplier data.

## What to push to GitHub

Push the full folder contents, keeping the file names the same:

- `index.html`
- `data/supplier_raw_data.json`
- `data/supplier_raw_data.xlsx`
- `README.md`

## Recommended GitHub repository setup

Repository name example:
- `zipline-supplier-selection-dashboard`

Recommended branch:
- `main`

## How to publish on GitHub Pages

1. Create a new GitHub repository.
2. Upload all files from this package to the repository root.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, choose:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save.
6. Wait a minute or two for GitHub Pages to publish the site.

Your site URL will usually look like:
`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## Important note about data files

The dashboard is currently self-contained and works from `index.html` alone.
The files in the `data/` folder are included so that:

- supplier data is not lost if the HTML is edited later
- the project is easier to maintain and rebuild
- you have a clean backup for future JSON-driven versions

## Best practice for sharing

If you are sharing this project with recruiters, managers, or classmates:

- share the GitHub Pages link for viewing
- keep the GitHub repository public if you want others to inspect the files
- keep the Excel and JSON files in the repo for transparency and maintainability

## Optional next improvement

A future version can make the dashboard read directly from `data/supplier_raw_data.json` instead of embedding the data in the HTML. That makes updates easier and is better for long-term maintenance.
