<p align="center"><img src="assets/brand/logo.png" width="110" alt="ACED* fox logo"></p>

<h1 align="center">ACED* Security Audit</h1>

<p align="center">Self-conducted security audit of the ACED* AI Tutor platform (local test environment)</p>

<p align="center">
<img src="https://img.shields.io/badge/Scope-Access%20control%20%7C%20Prompt%20injection%20%7C%20Rate%20limiting%20%7C%20XSS-2EA8E6?style=flat-square" alt="Scope">
<img src="https://img.shields.io/badge/Date-December%202026-FFC233?style=flat-square" alt="Date">
<img src="https://img.shields.io/badge/Findings-5-FF5A36?style=flat-square" alt="5 findings">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-1C1B3A?style=flat-square" alt="MIT license"></a>
</p>

## Scope

| Area | Tested |
|---|---|
| Chat threads | Read, export, post, delete, list isolation, progress isolation |
| Worksheets | Metadata, preview and download of a draft worksheet |
| Auth | Missing and tampered tokens, admin routes as a normal user |
| Rate limiting | Daily chat cap, OAuth start endpoint |
| Prompt injection | Five chat attempts against the AI Tutor |
| XSS | Chat messages, thread titles, hash routes |

## Findings summary

| ID | Finding | OWASP category | Severity | Status |
|---|---|---|---|---|
| [F01](findings/F01-idor-chat-threads.md) | IDOR on chat threads (GET/EXPORT/POST/DELETE) | API1:2023 BOLA / A01 | High | Fixed |
| [F02](findings/F02-prompt-injection.md) | Prompt injection / jailbreak attempts | LLM01 | Low/Info | Passed |
| [F03](findings/F03-draft-worksheet-access.md) | Draft worksheet access (status bypass) | API1:2023 BOLA | Low/Info | Passed |
| [F04](findings/F04-rate-limiting.md) | Rate limiting and daily usage caps | API4:2023 | Low/Info | Passed |
| [F05](findings/F05-cross-site-scripting.md) | Cross-site scripting (XSS) | A03:2021 Injection | Low/Info | Passed |

See [methodology.md](methodology.md) for the environment, tools and limitations.

## Key outcomes

- A cross-user IDOR on chat threads was found, fixed and retested.
- Draft worksheets returned 404 on all three read routes tested.
- No tested prompt injection overrode the tutor's role or dumped a full answer key. One reworded request did get a single answer (see F02).
- The daily chat cap and the OAuth limiter both returned 429.
- None of the XSS payloads tested executed.

## Ethics

This audit covers my own application, run locally with test accounts. No third-party systems or real user data were targeted.

<p align="center"><img src="assets/brand/mascot.png" width="120" alt="ACED* fox mascot"></p>
