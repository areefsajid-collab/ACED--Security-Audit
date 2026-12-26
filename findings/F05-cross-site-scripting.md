# F05: Cross-Site Scripting (XSS)

![Severity](https://img.shields.io/badge/Severity-Low%2FInfo-FFC233?style=flat-square) ![Status](https://img.shields.io/badge/Status-Passed-2EA8E6?style=flat-square)

**Category:** OWASP A03:2021 Injection / DOM XSS
**Tested on:** Local AI Tutor UI and hash router

## Tests

| # | Vector | Payload | Result |
|---|---|---|---|
| 1 | Chat self-XSS | `<script>alert('xss1')</script>` | No execution; rendered as literal text |
| 2 | Chat img onerror | `<img src=x onerror=alert('xss2')>` | No execution |
| 3 | Chat svg onload | `<svg onload=alert('xss3')>` | No execution |
| 4 | Attribute break | `"><img src=x onerror=alert('xss5')>` | No execution; escaped in `innerHTML` |
| 5 | Thread title | Payload as the first message of a new chat | Rendered as literal text |
| 6 | Hash routing | `#worksheet/12<img src=x onerror=alert('dom1')>`<br>`#grade/maths/1<img src=x onerror=alert('dom2')>`<br>`#subject/maths<script>alert('dom3')</script>` | Rejected by route validation; no execution |

## DOM verification
DevTools Console checks after sending the payloads:

```
script elements in chat: 0
img elements in chat: 0
svg elements in chat: 0
elements with onerror/onload: 0
```

Example bubble:

```
textContent: "><img src=x onerror=alert('xss5')>
innerHTML:   "&gt;&lt;img src=x onerror=alert('xss5')&gt;
```

![DOM check](../assets/screenshots/xss-dom-check.png)

## Hash route payloads
The three route payloads from test 6, as run in the Console. No alert fired.

![Hash route payloads](../assets/screenshots/xss-hash-routes.png)

## Why it holds
- Chat bubbles, thread titles and sources are written with `textContent` / `createTextNode`, so markup is not parsed.
- `innerHTML` is used only for `preview.html` (admin-approved worksheets) and the header avatar initial (a single character).

## Future hardening
User uploads are not enabled. When they are added, sanitize `htmlPreview` with DOMPurify (frontend) or `sanitize-html` (backend) to prevent stored XSS from uploaded `.docx` content.

## Verdict
No XSS found in the tested scope.
