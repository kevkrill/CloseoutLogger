# Closeout Logger

Search your project specification PDFs for closeout items and permit requirements and export the flagged paragraphs to CSV.

## Run locally

1. Download [closeout-extractor.html](closeout-extractor.html) to your computer.
2. Open it in a modern browser (the saved HTML file, not an online preview).
3. Select or drag in one or more specification PDFs.
4. Choose a requirement tab. **Permits** finds mentions of permits and permitting, as well as paragraphs under permit-related section or article headings.
5. Review the section number, article, PDF page, and extracted spec language. Export the visible results to CSV, which opens in Excel.

## Privacy

The app is a standalone HTML file with its PDF parser and worker embedded. It reads your PDFs using the browser's local file API and processes text on your device. It makes no AI or server calls. A Content Security Policy blocks network connections. CSV downloads are generated locally. You can disconnect from the internet before opening the app.

Only download and open the HTML file from a trusted copy of this repository. Do not commit specification PDFs or exported results to GitHub.

## Review

Matches are rule-based candidates, not confirmed permit obligations. The word "permit" can also be used as a verb, and unusual wording may be missed. Scanned PDFs need local OCR before review. Check the original specification and relevant contract documents.
