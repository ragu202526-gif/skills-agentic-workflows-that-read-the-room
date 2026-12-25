---
name: update-github-info
description: Update GitHub information for Mona's website from official GitHub blog sources.
intent: Keep Mona's practical GitHub website guidance current using official GitHub Blog and Changelog sources.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  github:
    mode: local
    toolsets: [default]
  edit:
  web-fetch:
  bash: false
  cli-proxy: false
safe-outputs:
  create-pull-request:
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and use its editorial guidance.

Use the web-fetch tool to read:

- https://github.blog/latest/
- https://github.blog/changelog/

Update `site/content/github-info.md` with short, practical summaries of relevant GitHub news and guidance. Mention the source for every update taken from the GitHub Blog or GitHub Changelog. Preserve Mona's existing editorial angle and current homepage themes; do not remove or rewrite unrelated content.

Use the configured `create-pull-request` safe output to propose the content update for Mona to review. Do not write directly to `main` or modify files outside `site/content/github-info.md`.

Before creating a pull request, confirm that the information is supported by one of the official pages above and that the proposed changes provide a meaningful editorial update. If there is no material update or the sources are unavailable or insufficiently evidenced, call `noop` with a brief reason and do not create a pull request.
