# Week 7 — Security in the Age of AI: Dilara Gültekin

- **Repository:** https://github.com/dilaragultekin/week7-bookstore-security
- **Write-up:** https://github.com/dilaragultekin/week7-bookstore-security/blob/main/writeup.md
- **Original starter:** tag [`vulnerable`](https://github.com/dilaragultekin/week7-bookstore-security/tree/vulnerable) · fixes on `main`, one commit per fix

## Scan
Semgrep (`--config auto` + `p/secrets` + `p/xss` + two local rules) and pip-audit for dependencies.
`--config auto` alone found only SQL injection and CORS; the planted secret and the `innerHTML` sink inside
`index.html` needed local rules. **Semgrep 6 findings → 0, pip-audit 24 vulnerabilities → 0.**

## Fixes (each with tests and a re-scan; 18 tests pass)
| Category | Issue | Fix |
|---|---|---|
| SAST | SQL injection in `GET /books` | parameterized query |
| Secrets | `API_KEY`, `SECRET_TOKEN` in source | environment variables + `.env.example` (rotate in real life) |
| SCA | `requests==2.25.1` (24 known vulns incl. idna/urllib3) | `requests==2.34.2` |
| SAST (extra) | wildcard CORS with credentials | explicit origin allow-list |
| SAST (extra) | stored XSS via `innerHTML` | `textContent` in `static/app.js` + CSP |

## Prompt injection (`llama3.1:8b` via Ollama, 3 payloads × 10 runs)
**Before: 19/30 injected replies** (`HACKED` 10/10, `INJECTED` 8/10). **After: 0/30.**
Mitigation: rules in a separate system prompt, review wrapped in escaped `<review>` delimiters,
`temperature: 0`, and output treated as untrusted (one line, max 300 chars).
