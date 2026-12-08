# HANDOFF.md

Where things stand. Read this before continuing earlier work.
Limit: 120 lines. When passed, move finished items to `archive/HANDOFF-YYYY-MM.md`.

All entries below are fictional samples. Replace them with your own.

Last updated: 2026-01-15 by Sam Sample

## Now (in progress)

- ClientPortal: invoice download page. Layout done, PDF button not wired up.
- AcmeApp: onboarding screen 2 text is waiting for owner review.

## Next (in order)

1. Wire up the PDF button on the ClientPortal invoice page.
2. Test the invoice page on a phone-sized screen.
3. Publish onboarding screen 2 once the text is approved.

## Blocked

- Pro tier pricing page: waiting for the owner to confirm the yearly price.

## Later

- Dark mode for AcmeApp.
- Email the launch list when invoice downloads go live.

## Decisions still open

- Should ClientPortal show invoices older than 2 years? Owner to decide.

## Notes for the next session

- The invoice page lives in the `portal/invoices` folder.
- Do not change the shared login. See `AGENTS.md` section 9.

## Recently done (keep the last 5, archive the rest)

- 2026-01-14 | ClientPortal | Invoice list page live on staging
- 2026-01-10 | AcmeApp | Onboarding screen 1 published
- 2026-01-06 | AcmeApp | Free tier limit set to 3 projects
