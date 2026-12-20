# Publish Skills to GitHub

Publish Muse skills you made (or co-created with your Muse) to a public GitHub repository so anyone can download and use them.

## Before you publish

1. **Separate yours from other people's.** Only publish skills you wrote or co-created. For third-party skills (someone else's repo, a vendor's official skill), link to the original instead of re-uploading; check the license first (MIT allows redistribution with attribution).
2. **Generalize each skill.** Remove anything that identifies a person or business: personal names, business names, account handles, private URLs, specific schedules, amounts, incident dates, and internal file paths. Replace them with generic phrasing ("your channel", "the profile already signed in to the service"). Keep the operational substance — rules, checklists, failure modes — that is the value.
3. **Re-scan after rewriting.** Grep the finished files once more for names, handles, URLs, dates and amounts before anything leaves the machine.

## Repository setup (the order matters)

- The Muse GitHub App **cannot create repositories** — `create_repository` returns "Resource not accessible by integration". Create the empty repository first in a browser where the user is signed in to GitHub (public, no README/.gitignore, so the first push is clean).
- A new repository is not automatically reachable: add it to the Muse GitHub App installation (github.com/apps → the Muse app → repository access). If the installation is set to "All repositories", this step is unnecessary.
- Then push with the connector's `push_files` (owner, repo, branch `main`, files as path+content pairs, one commit message). Batch several files per call. Read the repository back afterwards to verify what actually landed.

## Sponsor button (optional)

- Add `.github/FUNDING.yml` with `github: <username>` to show a Sponsor button on the repository.
- Receiving money needs a separate GitHub Sponsors enrollment by the account owner (bank/Stripe Connect, tax form, two-factor authentication). The FUNDING file alone does not enroll anyone; the button becomes useful after enrollment, which can happen any time later. Never enter the user's bank or tax information for them.

## Repository shape

- One folder per skill, each containing its `SKILL.md`, plus a root `README.md` listing every skill with a one-line description and how to install (copy the folder into your Muse skills directory).
- End each generalized SKILL.md with a line noting it was generalized for publication from a personal working skill.

## Provenance

Created 2026-12-21 at the user's request, from the first publication run of her own skill collection (repo `muse-skills`, account tamatsulu): 「この手順もスキルに作成できるように」.

個人用スキルを公開向けに汎用化したものです。
