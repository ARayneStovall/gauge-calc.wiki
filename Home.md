# gaugeCalc Contributor Wiki

gaugeCalc takes a knitting pattern PDF and a knitter's gauge, then stamps
recalculated stitch and row counts onto the PDF.

You do not need to knit or know the stitch-math code to contribute.
[Good first issues](https://github.com/ARayneStovall/gauge-calc/labels/good%20first%20issue)
are a good place to start.

## Start here

- [Getting Started](Getting-Started) - run the app locally
- [Contributing to GaugeCalc](https://github.com/ARayneStovall/gauge-calc/blob/main/CONTRIBUTING.md)
- [Architecture](Architecture) - follow a PDF through the system
- [Testing](Testing) - run the correct checks
- [Pattern Rules](Pattern-Rules) - understand how stitch counts may change
- [Privacy and Security](Privacy-and-Security) - keep pattern text and run data private
- [Troubleshooting](Troubleshooting) - solve common setup problems

## Read before changing pattern behavior

Changes to pattern parsing or recalculation need maintainer review:

- `src/llm/`
- `src/pipeline/`
- `src/rules/`
- `src/patterns/`

Open an issue or comment on an existing issue before building those changes.
New tests, comments, type fixes, and output-preserving refactors do not need
advance approval.
