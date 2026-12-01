# The Courage to LOVE — Next Round landing page

This is the updated **next-round interest** version of the free five-day email experience. The December 1–5, 2026 group has begun. The next dates are **not announced**, and the page does not promise immediate lesson delivery.

## Publishing to existing GitHub Pages repository

1. Open the existing GitHub repository for The Courage to LOVE landing page.
2. Replace its root `index.html` with the `index.html` in this ZIP. Do not change the repository's custom domain, Pages settings, or DNS records.
3. Commit. Verify the live page has the **Next dates coming soon** message and the GitHub Pages deployment has finished.
4. Test the signup form with a new email and verify it appears in Kit.

## IMPORTANT: Complete the Kit-side updates before promoting

The HTML embeds your existing Kit form exactly once:

`<script async data-uid="64ba5e9b5c" src="https://kristin-carbone33.kit.com/64ba5e9b5c/index.js"></script>`

Edit the form in Kit to align with the new page, since Kit controls the actual form fields, button, welcome message, and subscriber handling:

- Change any button/confirmation message promising a December 1 start or immediate lessons to **Get updates about the next group** / **You're on the list! I'll email you when the next dates are set.**
- Add or manually apply a distinct tag, e.g. **LOVE - Next Round**, to signups received after the December 1 cohort began. Keep this group separate from **LOVE - December 2026**.
- Confirm that the form's confirmation/incentive email doesn't promise instant delivery. If it does, update it too.
- Send a test signup and verify the expected tag. Do **not** send the current December broadcasts to these new signups unless you deliberately arrange catch-up delivery.

## Design / content

The section teasing the four ways, personal story, colors and existing Kit UID are unchanged. Only timing and enrollment-related copy changed. Files are standalone HTML/CSS; no build system required.

## When scheduling the next group

Once the next start date is set, update the page's start-date text (including metadata), the Kit confirmation, and your cohort tag; then schedule the new set of broadcasts for that group.
