---
name: update-github-info
description: Refresh GitHub Info with practical updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page current with concise, practical guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    max: 1
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Use web-fetch to read:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select only recent, relevant items that help developers learn GitHub faster.
Keep summaries short and practical, preserve the existing page's structure and
other useful content, and link each update to its GitHub Blog or Changelog
source. Do not add claims that the sources do not support.

Edit only `site/content/github-info.md`. If neither source has a useful update,
or the page already reflects the relevant information, make no changes and use
`noop` with a brief reason. If a required source or file cannot be read, use
`report_incomplete` to describe the blocker and do not propose an update.

When there is a meaningful change, open one non-draft pull request for Mona to
review. Summarize the updates and include the source links in the pull request
description. Never merge the pull request or write directly to the default
branch; use the configured `create-pull-request` safe output only.
