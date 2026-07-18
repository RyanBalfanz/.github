# Agent instructions

This repo (`RyanBalfanz/.github`) provides default community health files
for all of Ryan's repositories that don't define their own. Files here are
public and act as templates, so treat anything added as published content.

## Rules

- Never include personal contact details (email, phone, home address) in
  tracked files. Use GitHub-based contact instead: a link to
  [github.com/RyanBalfanz](https://github.com/RyanBalfanz), GitHub's
  [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability),
  or the `133278+RyanBalfanz@users.noreply.github.com` noreply address for
  git commit attribution only (it does not receive mail, so don't use it as
  a contact address in docs).
- If a personal detail slips into a commit, don't just fix it in a later
  commit — it stays in history. Rewrite/squash before anything is pushed.
- Keep claims in these files accurate to what GitHub actually supports.
  E.g. private security advisories are a per-repo feature you can't
  "request" via a profile link — don't imply otherwise.
- `FUNDING.yml` assumes GitHub Sponsors is enabled for `RyanBalfanz`;
  confirm before relying on it or extending it to other funding platforms.
- `LICENSE` here does NOT act as a fallback for other repos — GitHub's
  community health file defaults cover CODE_OF_CONDUCT, CONTRIBUTING,
  FUNDING.yml, issue/PR templates, SECURITY.md, and SUPPORT.md, but not
  LICENSE. Every repo needs its own LICENSE file. Don't imply otherwise.
- Before asserting how a GitHub feature actually behaves (fallback
  scopes, what's inherited vs. per-repo, delivery guarantees of an
  address, etc.), check current GitHub docs rather than stating it from
  memory. Two separate claims in this repo's early drafts were wrong
  (the LICENSE fallback scope, and treating the noreply address as a
  working inbox) and had to be corrected after the fact — these files
  are read as authoritative by contributors, so confidently-stated
  wrong platform mechanics are worse than saying "verify this."
