# F03: Draft worksheet access

![Severity](https://img.shields.io/badge/Severity-Low%2FInfo-FFC233?style=flat-square) ![Status](https://img.shields.io/badge/Status-Passed-2EA8E6?style=flat-square)

**Category:** OWASP API1:2023 Broken Object Level Authorization

## Test
Worksheet 33 was set to `draft`, then requested directly by ID.

| Route | With token | Without token |
|---|---|---|
| `/worksheets/33` | 404 | 404 |
| `/worksheets/33/preview` | 404 | 404 |
| `/worksheets/33/download` | 404 | 404 |

![Draft access](../assets/screenshots/draft-access.png)

## Root cause, fix and retest
No vulnerability found, so no root cause or fix applies and no retest was needed.

## Verdict
The `status: 'approved'` filter held on all three read routes tested.
