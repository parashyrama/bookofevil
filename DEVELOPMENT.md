# Development Handoff

## Current Work

This workspace contains a Markdown manuscript and a standalone HTML reading page for *Private Communication and Digital Asset Security*.

- `private-communication-digital-asset-security.md` contains the manuscript, including Chapters 1-6.
- `index.html` presents the book as a responsive reader with a contents list, print styling, reading progress, and an English/Bangla language switch. Bangla localization currently covers the interface, headings, introduction, and selected safety text. Most detailed chapter paragraphs remain English.
- `AGENTS.md` contains repository contribution guidance.

Chapter 6 documents an experimental BasicSwap 0.19.5 installation on Windows 10. It identifies the setup as version-specific, notes that native Windows use was discouraged by the project developers, and distinguishes reported results from unverified trading, synchronization, and long-term stability.

## Git Status

Git was initialized on branch `main`, but no commit was created. The environment denied writes to `.git/index.lock` while staging files. There is no configured remote. GitHub CLI authentication for `parashyrama` was invalid, and the environment could not reach GitHub.

The book and guide files were untracked at handoff. To commit them locally from this directory:

```powershell
git add AGENTS.md DEVELOPMENT.md index.html private-communication-digital-asset-security.md
git commit -m "Add private communication handbook"
```

To publish, create or choose the destination repository, configure its URL, authenticate GitHub CLI or Git credentials, then push:

```powershell
git remote add origin https://github.com/parashyrama/REPOSITORY-NAME.git
git push -u origin main
```

Replace `REPOSITORY-NAME` with the actual repository name. If `origin` already exists, inspect it with `git remote -v` instead of adding it again.
