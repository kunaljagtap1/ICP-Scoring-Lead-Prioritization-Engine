# Publishing Checklist

## Before publishing

- [ ] Confirm the Clay table still contains 200 records.
- [ ] Confirm final Priority Level counts: 19 High, 0 Medium, 0 Low, 180 Review, 1 Disqualified.
- [ ] Confirm the 180 Review records are described as not yet business-fit assessed.
- [ ] Confirm only 20 companies received AI qualification.
- [ ] Check that no private, sensitive, or customer-confidential data appears in screenshots.
- [ ] Capture screenshots directly from Clay.

## Recommended screenshots

Save approved screenshots in `assets/screenshots/`:

1. `01-source-and-cleaning.png` — company table with cleaned names and normalized domains.
2. `02-ai-qualification-sample.png` — AI qualification sample, with any sensitive details hidden.
3. `03-scoring-columns.png` — five component scores.
4. `04-total-score-and-priority.png` — Total ICP Score and Priority Level.
5. `05-final-counts.png` — final category counts or filtered views.

Do not add screenshots that expose personal contact data, email addresses, API keys, credentials, or private workspace information.

## GitHub publishing

1. Create a public repository named `icp-scoring-lead-prioritization`.
2. Upload the contents of this folder.
3. Check the README renders correctly.
4. Confirm Mermaid diagrams render in GitHub.
5. Add screenshots to `assets/screenshots/`.
6. Copy the repository URL for your LinkedIn post.

## LinkedIn publishing

- [ ] Add the repository link.
- [ ] Use the announcement in `linkedin-announcement.md`.
- [ ] Attach the Canva carousel.
- [ ] Avoid claiming that all 200 companies were AI-qualified.
