# Lab modules

One module = one topic worked on its own branch `vuln/NN` (see the lab rules in
[CLAUDE.md](../../CLAUDE.md)). Fill a row in when the module is planned; every fix carries a
regression test, a CI check and its classification.

| # | Module | Branch | OWASP Top 10:2025 | CWE | ASVS 5.0 | Status |
|---|--------|--------|-------------------|-----|----------|--------|
| 1 | | `vuln/01` | | | | not started |
| 2 | | `vuln/02` | | | | not started |
| 3 | | `vuln/03` | | | | not started |
| 4 | | `vuln/04` | | | | not started |
| 5 | | `vuln/05` | | | | not started |
| 6 | | `vuln/06` | | | | not started |
| 7 | | `vuln/07` | | | | not started |
| 8 | | `vuln/08` | | | | not started |
| 9 | | `vuln/09` | | | | not started |
| 10 | | `vuln/10` | | | | not started - findings below |
| 11 | | `vuln/11` | | | | not started |
| 12 | | `vuln/12` | | | | not started |
| 13 | | `vuln/13` | | | | not started |
| 14 | | `vuln/14` | | | | not started |
| 15 | | `vuln/15` | | | | not started |
| 16 | | `vuln/16` | | | | not started |
| 17 | | `vuln/17` | | | | not started |
| 18 | | `vuln/18` | | | | not started |

## Module 10 - findings to rework

Found while preparing this copy (2026-12-03). They are left as they are on purpose; module 10
works them out with tests and CI checks.

1. **One development password in 17 committed files.** The same default value is the PostgreSQL
   password in every service's `DefaultConnection` and the `RabbitMQ:Password` in the
   `appsettings.Development.json` files:
   - `Services/{AuditLog,Cart,Content,Identity,Order,Payment,Product,Review}Service/appsettings.json`
     (8 files);
   - `Services/{AuditLog,Cart,Content,Identity,Notification,Order,Payment,Product,Review}Service/appsettings.Development.json`
     (9 files).

   In the original project's history the same value was also the production broker password.
2. **The CI secrets scan only sees the newest commits.** `gitleaks/gitleaks-action` scans
   `<first>^..<last>` of the pushed commits on `push` and only the pull request's commits on
   `pull_request` (`--no-merges --first-parent`); the whole history is scanned only on
   `workflow_dispatch` or `schedule`, and `ci.yml` has neither.
3. **No rule for passwords in connection strings.** gitleaks' default rules do not match
   `Password=...` inside a connection string; a full-history scan of the original project missed a
   real cloud database password that way.
4. **UTF-16 files are not read.** A file saved as UTF-16 (for example a cloud CLI export written by
   PowerShell) is skipped by the scan, so its secrets go unnoticed.
