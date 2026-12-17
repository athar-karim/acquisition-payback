# Methodology and Validation

## Decision This Demo Supports

Compare signed, live, dropped and on-hold deals by signing cohort.

## Walkthrough

Switch signing year and compare expected payback with payback on delivered revenue.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and Limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. Compare like-for-like cohorts and treat contracts that have not gone live as pipeline, not delivered revenue.

## Technical Notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
