# GCP Cloud Shell — Security Testing Repo

Authorized security testing against own Google Cloud Shell instance.
Part of Google VRP research.

## Open in Cloud Shell

[![Open in Cloud Shell](https://gstatic.com/cloudssh/images/open-btn.svg)](https://shell.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https://github.com/015H1/gcp-cloudshell-test&cloudshell_open_in_editor=test-md.md)

## What This Tests

| File | Tests |
|---|---|
| `test-md.md` | Markdown preview — JS execution, origin, cookie access |
| `test-html.html` | HTML preview — sandbox attributes, DOM access |
| `test-svg.svg` | SVG rendering — script execution in SVG context |
| `test-iframe.html` | iframe sandbox — postMessage, parent access |
| `test-fetch.md` | fetch() from preview — path traversal, local file read |
| `test-env.md` | env var / metadata access from preview context |

## How to Use

1. Click "Open in Cloud Shell" above
2. Open DevTools in Cloud Shell preview (F12)
3. Click Preview on each test file
4. Observe: Console output, Network requests, Origin/domain

## Testing Goals

- [ ] What origin does the preview sandbox run under?
- [ ] Can preview JS read `document.cookie`?
- [ ] Can `fetch('../')` traverse outside the workspace directory?
- [ ] Can preview access `window.parent` / `window.top`?
- [ ] Can SVG execute `<script>` tags?
- [ ] Can preview make external network requests?
- [ ] What CSP headers does the preview frame have?
