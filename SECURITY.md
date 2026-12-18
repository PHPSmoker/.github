# Security Policy

## Local-First Architecture

All **PHPSmoker Studio** applications (`EventCut Studio`, `Video Montage Studio`, `AI Video Director MCP`) run **100% locally** on your machine (`127.0.0.1` loopback by default) and never transmit user media files to external servers.

## Reporting a Vulnerability

If you discover a security issue (for example, command injection via crafted filenames in FFmpeg calls, path traversal, or unsafe local server exposure), please **do not open a public issue** right away.

Instead, report it privately via:
- **GitHub Private Vulnerability Reporting** (under the repository's **Security → Advisories → Report a vulnerability** tab, if enabled), or
- Contact via [phpsmoker.pl](https://phpsmoker.pl).

Please include:
- Affected repository and version
- Clear steps to reproduce (or a minimal PoC)
- Potential impact

We will acknowledge reports as quickly as possible and coordinate a fix before public disclosure.
