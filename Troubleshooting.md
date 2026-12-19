# Troubleshooting

## The frontend cannot reach the backend

- Confirm the backend is running at `http://localhost:3001`.
- Confirm `VITE_API_URL`, if set, points to the backend.
- Check the browser console and backend terminal for CORS or network errors.

## Gemini authentication fails

Check for an exported shell value before the `.env` file:

```bash
echo "$GEMINI_API_KEY"
```

A shell value takes priority over `.env`. Remove or replace an incorrect exported
value, or update `.env`, then restart the backend.

## PDF parsing refuses the upload

GaugeCalc only accepts text-based knitting patterns. It refuses:

- Crocheted patterns
- Scanned PDFs with too little readable text

A knitting pattern containing a crochet edging can still be processed.

## The stamped number looks out of position

Stamp layout depends on the PDF's text placement and glyph widths. Check the
pattern text and diagnostics with the scripts described in
[docs/development.md](https://github.com/ARayneStovall/gauge-calc/blob/main/docs/development.md).

Do not upload the PDF or a screenshot containing pattern text to a public issue.
Provide only a code issue, a page number, and a reproduction description unless
the maintainer has a secure way to receive the file.
