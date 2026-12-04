# HalalCheck

A clean, mobile-first bilingual (Bangla / English) ingredient-screening website.

## Features

- Scan a product barcode with a supported phone browser camera, upload a barcode image, or enter the barcode manually.
- Barcode product data is fetched through the Node server from the Open Food Facts API v3.
- Photograph or upload an ingredient panel; Tesseract.js extracts English and Bangla text in the browser.
- Review OCR text, edit it, and rerun the ingredient screen.
- Three conservative outcomes: strong non-halal indicators, ingredients needing verification, and no listed red flags found.
- Recent-check labels are stored locally in the user's browser only.
- No login, analytics, image upload service, or database is included.

## Run locally

Requires Node.js 18 or later.

```bash
npm start
```

Open http://localhost:3000.

## Deploy on Railway

1. Push the files in this folder to a new GitHub repository.
2. In Railway, create a project and deploy that repository from its `main` branch.
3. Railway detects `railway.json`, starts `npm start`, and checks `/health`.
4. Generate a public Railway domain. Camera access requires HTTPS.

## Important scope and limitations

This site is an ingredient-screening aid, not a halal certification authority, fatwa, or substitute for a qualified scholar or recognised halal certifier. It does not inspect manufacturing lines, cross-contact, ingredient suppliers, slaughter methods, or the validity of halal certificates. It intentionally does not declare a product definitively halal when no warning ingredient is found.

Barcode information comes from Open Food Facts, a community-maintained database. Product records may be missing or incomplete. OCR can misread label text; users must correct the extracted text before using the analysis. Some ingredients have multiple sources and halal assessments may vary between authorities.

The browser camera requires permission and an HTTPS origin (or localhost). Live barcode scanning uses the browser Barcode Detection API where supported; if not available, the barcode can still be entered manually or read from a photo on supported devices. Ingredient OCR uses Tesseract.js and may download language data on first use.

## Data handling

Ingredient photo OCR runs in the browser; uploaded image bytes are not sent to this app's server. Barcode numbers are sent to this app's server, which requests public product data from Open Food Facts. The last few scan labels are stored in local browser storage; the complete scan results are not saved on a server.
