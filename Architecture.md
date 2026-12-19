# Architecture

## Request flow

1. The knitter selects a PDF. The frontend calls `POST /api/sizes` to find the
   pattern's available sizes.
2. The knitter enters their gauge and selects the size they are making.
3. On submission, `POST /api/rescale` extracts the PDF text and positions.
4. An LLM parser returns the pattern's gauge and structured sections.
5. Deterministic rules rescale counts and keep knittable stitch multiples.
6. `pdf-lib` stamps recalculated numbers over the original PDF.
7. The results page reports changes, notes, and numbers left at the pattern's gauge.

## Backend

Main areas:

- `src/server.ts`: Express routes and multipart responses
- `src/pipeline/`: PDF reading, parsing, matching, stamping, and results
- `src/rules/`: general gauge and stitch-count rules
- `src/patterns/`: patterns whose numbers must work together
- `src/llm/`: Gemini and optional Claude parsing
- `src/db/`: optional Postgres run recording
- `src/scoring/`: accuracy and stamp comparison

The detailed file-by-file reference is
[docs/development.md](https://github.com/ARayneStovall/gauge-calc/blob/main/docs/development.md).

## Frontend

The frontend is React, TypeScript, and Vite in `frontend/`. It provides the
upload form and the stamped-PDF results page.

Frontend tests belong in `frontend/test/`. Backend tests belong beside the TypeScript
file they test.
