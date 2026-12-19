# Privacy and Security

## Pattern content

Never commit pattern PDFs. Designers own the copyright, and text in an uploaded
pattern may expose private or proprietary material.

Private answer keys, stamp keys, compare parses, and saved pattern text belong
in a separate private repository or ignored local folder.

Never log pattern text or LLM output in production. Debug logging is limited to
code behind `process.env.DEBUG === "1"`.

## Run recording

Run recording is optional and controlled by `DATABASE_URL`. It is not needed for
local development or unit tests.

Recorded information is limited to items described in the repository privacy
note. Do not add IP addresses, file names, PDFs, or new run fields without
maintainer approval and a privacy-note update.

If the privacy behavior changes, update both the code and
`frontend/index.html`; the privacy note and recording behavior must remain in
agreement.

## Secrets

Do not commit:

- Gemini or Claude API keys
- Database connection strings
- Deployment credentials
- GitHub workflow secrets
- Private evaluation data

The existing `.gitignore` covers local environment files and generated test
outputs, but always review `git diff` before committing.
