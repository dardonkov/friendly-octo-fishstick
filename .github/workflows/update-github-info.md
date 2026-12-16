---
name: update-github-info
description: Keep the GitHub Info website current with practical, source-backed updates for Mona.
intent: Keep Mona's GitHub Info website current with useful developer guidance verified against recent official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  model: deepseek-flash
  copilot-sdk: true
  env:
    COPILOT_PROVIDER_BASE_URL: https://api.deepseek.com
    COPILOT_MODEL: deepseek-flash
    COPILOT_PROVIDER_API_KEY: ${{ secrets.DEEPSEEK_API_KEY }}
    COPILOT_PROVIDER_TYPE: openai
    COPILOT_PROVIDER_WIRE_API: completions
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [repos, pull_requests]
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    reviewers: [monalisa]
    draft: false
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info for Mona

Read `notes/mona-notes.md` and `site/content/github-info.md` before making changes.
Fetch both https://github.blog/latest/ and https://github.blog/changelog/ with the
web-fetch tool. Also web-fetch https://awesome-copilot.github.com/workflows/ and
consider relevant Awesome Copilot workflows as a source for practical developer
guidance. Use only recent, relevant information from the GitHub Blog and relevant
workflows from Awesome Copilot that help developers learn GitHub faster. Keep
summaries short and practical, preserve the existing editorial direction, and
link each update to its source.
Do not add unsupported claims or duplicate information already on the page.

Edit only `site/content/github-info.md`. Before proposing changes, check open
pull requests for an existing proposal covering the same update; do not create a
duplicate. If the sources contain no useful new information, make no edits and
use `noop` with a brief reason. If either source cannot be fetched, do not guess
or make partial updates; report the missing evidence with `report_incomplete`.

When there is a useful change, use the configured `create-pull-request` safe
output to open a non-draft pull request against `main` for Mona (`monalisa`) to
review. Summarize the changes and link their sources in the pull request. Never
write directly to `main` or change any other file.
