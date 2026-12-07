# First Take × ●●● UNINTERRUPTED Website

A responsive, single-page static website built with HTML, CSS and vanilla JavaScript. It is ready to deploy on Vercel without a build step.

## Files

- `index.html` — all nine website sections, navigation, responsive styling and the interactive Systems Check.
- `assets/glasses-on-stacked-books.jpg` — custom still-life artwork used in the About Us hero.

## Deploy to Vercel

1. Upload the contents of this folder to the root of the GitHub repository.
2. Confirm `index.html` is at the repository root and `assets/` is beside it.
3. In Vercel, import the GitHub repository.
4. Select **Other** as the framework if prompted.
5. Leave Build Command and Output Directory empty/default; do not add a build step.
6. Deploy.

## Google Analytics 4

The GA4 script is already included but inactive. In `index.html`, replace both occurrences of `G-XXXXXXXXXX` with the real GA4 Measurement ID (format: `G-XXXXXXXXXX`). Save and redeploy. Confirm data collection in GA4 Realtime after visiting the deployed site.

## Systems Check privacy

The diagnostic runs in the visitor's browser. Selecting statements and generating a readout does not submit data to a server. The visitor must deliberately choose **Choose to send results**, which opens WhatsApp with the readout prepared. The visitor can review or cancel before sending.

## Editing

All website content, styles and scripts are in `index.html`. The still-life artwork is in `assets/executive-desk.svg`. Replace or update these files in GitHub and Vercel will redeploy when connected to the repository.
