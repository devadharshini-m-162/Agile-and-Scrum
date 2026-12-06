# INVEST Review and Vertical Splits

The imported stories are small enough for a first backlog, but these stories need explicit refinement:

- `Upload loss photos and invoices` should be split vertically into upload one supported file, upload multiple evidence files, and show upload progress.
- `Client-side file validation and malware scan` should be split into client validation and server-side malware scanning.
- `SMS and email notification on claim milestone` should be split into status notification and settlement-approval notification.

Each split delivers a usable customer or operational outcome; none is divided into separate UI, API, and database tasks.

## Estimate review

The outliers are the 5-point stories involving security scanning, progress tracking, and settlement detail. They remain 5 because each crosses validation or workflow boundaries. The complete imported backlog is 46 story points.
