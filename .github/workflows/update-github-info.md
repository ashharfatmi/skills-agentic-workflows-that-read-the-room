---
name: update-github-info
description: Update Mona's GitHub information page from official GitHub sources and Awesome Copilot workflows.
intent: Keep Mona's GitHub information page current with practical, sourced updates from official GitHub sources and the Awesome Copilot workflows catalog.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-4o
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
    draft: false
    if-no-changes: "warn"
    max: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow Mona's editorial guidance.

Use web fetch to review:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Add Awesome Copilot workflows to the sources: https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical GitHub information that is relevant and supported by those sources. Preserve the existing page structure unless a source-supported update clearly requires a change. Add or refresh source links for every change derived from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows catalog.

Only create a pull request when the fetched sources provide meaningful, current updates that are missing or inaccurate in the page. If no meaningful change is supported, do not edit the file and call `noop` with a brief reason.

Create one pull request for Mona to review. Give it a clear title and summary the changes, source links, and reason for the update.
