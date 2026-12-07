# First Take × ●●● UNINTERRUPTED Website

This is the complete static website package for deployment on Vercel.

## Files

- `index.html` — the complete website, including all nine sections, responsive layout, navigation and interactive Systems Check.
- `assets/black-gold-workspace.jpg` — the photographic hero image.

## Upload to GitHub

1. Extract this ZIP file.
2. Open your GitHub repository and select the `main` branch.
3. Upload the contents of this folder, not the ZIP file itself.
4. Keep `index.html` at the repository root.
5. Keep the `assets` folder beside `index.html`, with `black-gold-workspace.jpg` inside it.
6. Commit the files to `main`.

Your repository should look like this:

    index.html
    README.md
    assets/
      black-gold-workspace.jpg

## Deploy on Vercel

1. Import the GitHub repository into Vercel, or open the existing Vercel project.
2. Set Framework Preset to `Other`.
3. Leave the Build Command empty.
4. Leave the Output Directory empty/default.
5. Set the Root Directory to `.` (the repository root).
6. Deploy.

## Google Analytics 4

GA4 is included but inactive until you add your own Measurement ID. In `index.html`, find `G-XXXXXXXXXX` and replace it with your actual GA4 Measurement ID. Do not leave the placeholder if you want analytics to collect data.

## Systems Check privacy

The Systems Check runs in the visitor's browser. Results are not automatically submitted. The visitor chooses whether to open WhatsApp with the readout prepared and can review or cancel before sending.

## Editing

Website text, layout, styles and scripts are in `index.html`. The hero photograph is in `assets/black-gold-workspace.jpg`. Keep the filename and folder path exactly as shown unless you also update the image reference in `index.html`.
