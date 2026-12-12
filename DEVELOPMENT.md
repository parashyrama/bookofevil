# Development Handoff

## Current Work

This workspace contains a Markdown manuscript and a standalone HTML reading page for *Private Communication and Digital Asset Security*.

- `private-communication-digital-asset-security.md` contains the manuscript, including Chapters 1-7 and a preview of Chapter 8.
- `index.html` presents the book as a responsive reader with a contents list, print styling, reading progress, and an English/Bangla language switch. The reader's prose, headings, lists, tables, glossary, and routine are localized. Commands, product names, URLs, addresses, and cryptographic examples remain in their original technical forms.
- `AGENTS.md` contains repository contribution guidance.

Chapter 6 documents an experimental BasicSwap 0.19.5 installation on Windows 10. It identifies the setup as version-specific, notes that native Windows use was discouraged by the project developers, and distinguishes reported results from unverified trading, synchronization, and long-term stability.

Chapter 7 documents a Litecoin wallet deposit and withdrawal experiment. It reports the return exchange deposit as detected and processing, and explicitly says an LTC-to-XMR atomic swap was not tested. The HTML reader has matching English and Bangla chapter content.

## Chapter 8 and payment demo

Open index.html directly with `start "" index.html` in Windows CMD. No build is required. Publish only the public files from Git. The ignored local _private directory holds the full Chapter 8 manuscript and both reader versions. Keep a separate private backup. Never serve the entire working directory, including _private, over HTTP.

The static reader uses access.css for themes and layouts, access.js for the dialogs and demo-api.js for the simulation. Change price in demo-api.js for new invoices. Local storage holds the mock invoice and session storage holds an example key for the current tab. Any correctly formatted example key can open the sample. These values convey no authorization.

1. Read Chapter 7, then open Chapter 8 and select Unlock Complete Book.
2. Simulate detection. Reload and resume the same invoice. Try each problem under Development and select Check again.
3. Simulate three confirmations, collect the example key, copy or download it and open the sample.
4. Reload to check session continuity. End the demo session. Try an invalid key, then paste or upload the example and unlock. Use a fresh browser profile to start another invoice.
5. Check English and Bangla navigation, dark mode, keyboard focus, Escape, print preview and widths of 320, 390, 768 and 1280 pixels. The payment dialog is in English.

## Proposed Python service

Replace the demo adapter with an asynchronous server client. Remove simulation controls and local entitlement state from production. GitHub Pages can serve the static reader. The service needs a reachable secure origin and a browser session policy.

| Request | Server responsibility |
| --- | --- |
| POST /api/invoices | Issue or resume an invoice idempotently with the server price, address and expiry. |
| GET /api/invoices/{id}/status | Return received amount, confirmation progress, delays and underpayment. Support retry and reconciliation. |
| POST /api/access/claim | Verify the paid invoice and claimant, issue a secure credential and establish a session. Handle interrupted claims. |
| POST /api/access/verify | Validate the submitted key and renew a secure HTTP-only session. |
| GET /api/books/{bookId}/chapters/{chapterId} | Enforce authorization on every request and deliver private localized content with private cache controls. |

Keep payment monitoring and secrets on the server. Exclude credentials from URLs and logs. Restore expired sessions through verification. The separate receiving-address panel displays a real static XMR subaddress and book-xmr.png. This QR encodes only the address. It cannot associate payments with invoices. Keep the demo isolated and issue unique payment destinations for production invoices.
