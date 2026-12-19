# Testing

Run the same checks used by CI.

## Backend

```bash
npm test
```

This builds the backend and runs every `*.test.ts` beside the source files.
The unit tests do not call an LLM or require a database.

## Frontend

```bash
cd frontend
npm run lint
npm test
npm run build
```

## Browser check

Upload a real, text-based knitting pattern PDF and verify that the stamped result
and results page make sense. This is a manual contribution check unless the issue
specifies another reproduction.

## Changes to parsing or stitch math

For changes under `src/llm/`, `src/pipeline/`, `src/rules/`, or `src/patterns/`,
maintainer review is required before merge.

The maintainer may run:

```bash
npm run compare -- main
npm run score
npm run test:patterns -- --repeat 3
```

Saved parses and private pattern evaluation data make these checks more
repeatable. Never add pattern PDFs or private answer-key files to this repository.

See [docs/development.md](https://github.com/ARayneStovall/gauge-calc/blob/main/docs/development.md)
for scripts and
[checking accuracy](https://github.com/ARayneStovall/gauge-calc/blob/main/docs/checking-accuracy.md)
for score definitions.
